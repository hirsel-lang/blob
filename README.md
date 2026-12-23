# Store Blob HTTP routes

`hirsel.ai/blob@1` provides HTTP routes for `store.Blobs[K]` collections.
It requires Hirsel 0.4.4 or newer.

## Uploads

Mount `upload_route(handler, body_max)` in Runner's raw router. This sets
the decoded body limit even when the listener's default differs. Call
`upload` with the responder, collection, key and a scoped writer callback.
The fill loop uses the collection's configured chunk size and makes one
writer call per chunk. A successful upload commits one final attachment.
A read, allocation, quota or writer failure after begin calls abort.

Use `apply` inside the Store transaction for each submitted operation. A
writer must return settled results. Authorize begin and recheck authorization
in the final attach transaction. An `auth.transact` handler can call `apply`
with its scoped proof. Let the upload's trusted cleanup path abort its
own staging ID after an authorization failure or expiry. A failed abort
is reported to the caller. Store aging and sweep handle reclamation of
abandoned data, including cleanup after process loss.

### Raw uploads

`upload_raw` keeps a request body under its own SHA-256 digest. Give it the
collection, a function from the 32 digest bytes to a key, and a writer. The
writer receives `Append` for each chunk and one `Keep` at the end. It returns
`Kept { key, size }`.

`Keep` attaches the content, or drops the new copy when the key already
exists. `apply` checks that inside the transaction it runs in. Write the
record that refers to the content in that same transaction: a concurrent
delete then either comes first, and the new copy is attached, or comes after
and sees your record. Check for remaining references in the transaction that
deletes content.

Nothing is visible before `Keep` commits. A lost connection, a full Store, a
body over its limit or a refusal by the writer aborts the staged copy. When
the process dies or the handler is cancelled, Store's sweep reclaims it.

A full disk stops the Store: the open upload gets the writer's error, and
every later write fails until you free some space and open the Store again.
Acknowledged uploads are still there, and the sweep reclaims the refused one.

Set two limits for large files. `std.http` ends a request body after `body_ms`
and a handler after `handler_ms`, 30 seconds each by default. A Tiered
Directory Store keeps about 13 KB of memory for each chunk until its next
checkpoint, and a chunk adds only about 245 bytes to the journal that
`checkpoint_bytes` counts. With 64 KiB chunks, a `checkpoint_bytes` of 256 KiB
makes a checkpoint about every 64 MiB.

[`tests/upload`](tests/upload/main.hirsel) runs these cases against a real
server: a small file system that runs full, server processes killed around an
upload, and one upload of any size for measuring.

### Forms

`upload_form` reads a `multipart/form-data` body. It stages each file while
it arrives and returns the plain fields and the kept files in form order.
One `Keep` after the closing delimiter makes all files visible, or none. A
form without files still sends an empty `Keep`. Any error aborts every
staged upload.

A part with a `filename` parameter is a file. `FormCaps` bounds the form:

| Limit | Applies to | Counts |
|---|---|---|
| `wire.total` | whole form | request body bytes |
| `wire.parts` | whole form | parts |
| `wire.headers` | each part | its header block |
| `wire.part` | each part | its content |
| `files` | whole form | files |
| `file_total` | whole form | content bytes of all files |
| `fields` | whole form | plain fields |
| `field_bytes` | each field | its value |
| `held` | whole form | all names, values, file names and media types, and `FORM_ROW` for each field and file |

`upload_form` also needs memory for two Store chunks and one header block.

A client's file name and media type are data. Show them, but never build a
path or a key from them.

## Downloads

Authorize the key before serving it. Supply `Bound` with the request's
`runner.LiveBinding` when an authenticated download needs expiry and
revocation checks. Pass a reader and snapshot from the same Store. Give
the route a stream allowance and a send endpoint for a bounded read queue.
The listener's owner scope runs `serve_reads` with that queue, its
worker count, the maximum Store chunk size (`store.blob_limits(collection).chunk`),
and the per-worker byte allowance. A worker reads each chunk from Store once,
keeps it in a `Shared[Bytes]` only while unread bytes remain in that chunk,
and answers each pull with a slice of it that the stream writer sends
without a copy. `serve_reads` validates `bytes_per_worker` upfront against
`min_worker_bytes(chunk_bytes)` (one chunk plus overhead) and returns
`Error(WorkerBytesTooSmall(..))` when below the floor. When the allowance fits
one chunk, chunk-crossing reads release the prior chunk and wait for any
in-flight slice to finish before reading the next chunk; giving at least
`2 * min_worker_bytes(chunk_bytes)` allows pipelined reads across chunk
boundaries. Choose stream event space for one output item and the pull request.
Credit bounds the number of queued output items. `serve_reads` returns
`Ok(bytes_read)` once the job queue closes and every transfer ends.

The response retains its snapshot while pulling chunks. HEAD and
conditional refusals release the reader without sending a read job. GET
reuses the standard library's conditional, single-range and multipart
response logic, including its attachment, nosniff and sandbox headers.
