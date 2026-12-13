# Interface: ChunkStreamOptions

Defined in: bee-js/src/chunk/stream.ts:39

## Properties

### busyRetries?

> `optional` **busyRetries**: `number`

Defined in: bee-js/src/chunk/stream.ts:64

How many times a request answered with [ChunkStreamStatus.BUSY](../enumerations/ChunkStreamStatus.md#busy) is sent again, with an
exponential backoff starting at 100 ms. Defaults to 5.

***

### cache?

> `optional` **cache**: `boolean`

Defined in: bee-js/src/chunk/stream.ts:52

Whether the node caches the chunks it retrieves from the network for [ChunkStream.get](../classes/ChunkStream.md#get).
Defaults to the node's default (`true`). Can be overridden per request.

***

### maxInFlight?

> `optional` **maxInFlight**: `number`

Defined in: bee-js/src/chunk/stream.ts:58

Maximum number of requests waiting for a reply. Further requests are queued in bee-js and
sent as replies arrive. Defaults to 64, at most 1024.

***

### postageBatchId?

> `optional` **postageBatchId**: `string` \| `Uint8Array`\<`ArrayBufferLike`\> \| [`BatchId`](../classes/BatchId.md)

Defined in: bee-js/src/chunk/stream.ts:46

Postage batch used by [ChunkStream.put](../classes/ChunkStream.md#put) when it is called without a stamp.

It is sent with every upload request rather than as a connection header, so it works the
same way in browsers, which cannot set WebSocket headers.
