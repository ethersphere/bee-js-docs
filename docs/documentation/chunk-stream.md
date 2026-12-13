---
title: Chunk stream
id: chunk-stream
slug: /chunk-stream
sidebar_label: Chunk stream
description: Upload and download individual chunks over one WebSocket connection with bee.chunk.openStream.
---

A chunk stream is a WebSocket connection to your Bee node over which you download and upload individual chunks. Requests are pipelined: you can send many before the first reply arrives, and downloads and uploads can be mixed on the same connection. Use it when your application works with chunks directly, for example when it splits data into chunks itself with `ChunkSplitter` or reads a file chunk by chunk.

For uploading and downloading files, directories and arbitrary data, use the methods described in [Upload and Download](./upload-download.md) instead.

## Requirements

- The chunk stream requires Bee 2.8.4 or newer. On an older node, `bee.chunk.openStream` throws a `BeeError`.
- Downloads work on any node. Uploads need a light or full node, and a usable postage batch or a [pre-signed stamp](#pre-signed-stamps).

## Open a stream

```js
import { Bee } from '@ethersphere/bee-js'

const bee = new Bee('http://localhost:1633')
const postageBatchId = 'f1e4ff753ea1cb923269ed0cda909d13a10d624719edf261e196584e9e764e50'

const stream = await bee.chunk.openStream({ postageBatchId })
```

All options are optional:

| Option | Default | Description |
| --- | --- | --- |
| `postageBatchId` | none | Batch that `put` uses when it is called without a stamp. |
| `cache` | The node's default, `true` | Whether the node caches chunks it retrieves from the network for `get`. |
| `maxInFlight` | `64` | Maximum number of requests waiting for a reply. Further requests wait in bee-js until a reply arrives. At most 1024. |
| `busyRetries` | `5` | How many times a request is sent again when the node answers that its queue is full. The delay starts at 100 ms and doubles with each retry. |

## Upload chunks

`put` uploads a content addressed chunk, a single owner chunk, or a chunk produced by `ChunkSplitter`. It resolves once the node has pushed the chunk to the network, because uploads on the stream are always direct.

```js
const chunk = bee.makeContentAddressedChunk('Hello, Swarm!')

await stream.put(chunk)
```

To upload a larger piece of data, split it into chunks with `ChunkSplitter` and put each chunk as it is produced. Collect the promises and wait for all of them, so that the uploads run in parallel:

```js
import { ChunkSplitter } from '@ethersphere/bee-js'

const uploads = []
const reference = await ChunkSplitter.split(data, {
  onChunk: async chunk => {
    uploads.push(stream.put(chunk))
  },
})

await Promise.all(uploads)

console.log('Root reference:', reference.toHex())
```

The returned reference is the root chunk's address. `bee.data.download(reference)` downloads the data from any node.

### Choosing the batch

A batch passed to `put` overrides the stream's `postageBatchId`:

```js
await stream.put(chunk, otherPostageBatchId)
```

bee-js sends the batch with every upload request. A stream opened without `postageBatchId` therefore needs a batch or stamp on each `put`.

### Pre-signed stamps

Instead of a batch ID, `put` accepts a stamp that is already signed, for example one created with a `Stamper` by the batch owner, or with `bee.createEnvelope` on the node that owns the batch:

```js
import { Stamper } from '@ethersphere/bee-js'

const stamper = Stamper.fromBlank(batchOwnerPrivateKey, postageBatchId, batchDepth)
const envelope = stamper.stamp(chunk.address.toUint8Array())

await stream.put(chunk, envelope)
```

The node checks the stamp against the batch, so it needs to know the batch. Ultra-light nodes do not track batches and reject uploads with pre-signed stamps.

## Download chunks

`get` downloads a chunk by its address and returns its data. For a content addressed chunk this is the span followed by the payload. For a single owner chunk it is the full chunk data, including the identifier and signature.

```js
const data = await stream.get(chunk.address)
```

Set `cache` to override the stream's `cache` option for one request:

```js
const data = await stream.get(address, { cache: false })
```

`get` takes 32-byte chunk addresses only. To read an encrypted chunk, get it by its address and decrypt it.

## Errors

When the node cannot complete a request, the promise rejects with a `ChunkStreamError`. Its `status` says why, and `reason` carries the node's message. Other requests on the stream are not affected.

```js
import { ChunkStreamError, ChunkStreamStatus } from '@ethersphere/bee-js'

try {
  await stream.get(address)
} catch (error) {
  if (error instanceof ChunkStreamError && error.status === ChunkStreamStatus.NOT_FOUND) {
    console.log('Chunk not found:', error.reason)
  }
}
```

| Status | Meaning |
| --- | --- |
| `NOT_FOUND` | The node does not have the chunk, and the peers it asked did not return it. The chunk may still exist, so you can retry later, a limited number of times. |
| `UNAVAILABLE` | The node ran out of peers to ask. The chunk may or may not exist. Retry later, a limited number of times. |
| `BAD_REQUEST` | The request was invalid, for example because the address does not match the chunk data or the batch does not exist. |
| `BUSY` | The node's request queue is full. bee-js retries these requests (see `busyRetries`) and rejects with this status once the retries are used up. |
| `ERROR` | The node failed to complete the request, for example because the batch is full. |

If a request for a chunk is still waiting for its reply, another request of the same kind for that chunk shares its result instead of being sent again.

## Upload throughput

A Bee node works on at most 8 uploads of one stream at a time, while it waits for each chunk to be pushed. To upload many chunks faster, open several streams and spread the uploads across them:

```js
const streams = await Promise.all([1, 2, 3, 4].map(() => bee.chunk.openStream({ postageBatchId })))

await Promise.all(chunks.map((chunk, i) => streams[i % streams.length].put(chunk)))
```

## Close a stream

```js
await stream.close()
```

`close` rejects requests that are still waiting for a reply. `stream.closed` resolves with the close code and reason when the connection ends, also when the node closes it, for example when it shuts down. Requests that were rejected because the stream closed were not confirmed: open a new stream and send them again.

An idle stream stays open. The node pings the connection periodically, and the WebSocket client answers automatically.

## Browsers

Browsers cannot set headers on a WebSocket connection, so the `headers` of the Bee options are not sent when the stream is opened in a browser. This rules out nodes that require an authorization header. Batches are sent with each upload request, so uploads work the same way as in Node.js.
