# Class: ChunkStream

Defined in: [bee-js/src/chunk/stream.ts:177](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/chunk/stream.ts#L177)

A WebSocket connection to a Bee node's `/chunks/stream` endpoint, over which chunk downloads and
uploads are pipelined. Requires Bee 2.8.4 or newer.

Requests are matched to replies by chunk address. A second request of the same type for a chunk
that is still waiting for its reply shares the first request's result.

Open one with `bee.chunk.openStream`.

## Properties

### closed

> `readonly` **closed**: `Promise`\<[`ChunkStreamCloseEvent`](../interfaces/ChunkStreamCloseEvent.md)\>

Defined in: [bee-js/src/chunk/stream.ts:181](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/chunk/stream.ts#L181)

Resolves when the connection is closed, by either side.

## Accessors

### pending

#### Get Signature

> **get** **pending**(): `number`

Defined in: [bee-js/src/chunk/stream.ts:214](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/chunk/stream.ts#L214)

Number of requests that are queued or waiting for a reply.

##### Returns

`number`

## Methods

### close()

> **close**(): `Promise`\<[`ChunkStreamCloseEvent`](../interfaces/ChunkStreamCloseEvent.md)\>

Defined in: [bee-js/src/chunk/stream.ts:297](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/chunk/stream.ts#L297)

Closes the connection. Requests without a reply are rejected.

#### Returns

`Promise`\<[`ChunkStreamCloseEvent`](../interfaces/ChunkStreamCloseEvent.md)\>

***

### get()

> **get**(`address`, `options?`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [bee-js/src/chunk/stream.ts:230](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/chunk/stream.ts#L230)

Downloads a chunk by its address.

Encrypted references (64 bytes) are not supported: get the chunk by its 32-byte address and
decrypt it.

#### Parameters

##### address

Address of the chunk.

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`Reference`](Reference.md)

##### options?

[`ChunkStreamGetOptions`](../interfaces/ChunkStreamGetOptions.md)

#### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

The chunk data: span and payload for a content addressed chunk, or the full data of a
single owner chunk.

#### Throws

[ChunkStreamError](ChunkStreamError.md) when the node answers with a status other than `OK`, for
example `NOT_FOUND`.

***

### put()

> **put**(`chunk`, `stamp?`): `Promise`\<`void`\>

Defined in: [bee-js/src/chunk/stream.ts:257](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/chunk/stream.ts#L257)

Uploads a chunk. Resolves once the node has pushed the chunk to the network: uploads on the
stream are always direct.

#### Parameters

##### chunk

A content addressed chunk, a single owner chunk, or a chunk from `ChunkSplitter`.

[`Chunk`](../interfaces/Chunk.md) | [`SingleOwnerChunk`](../interfaces/SingleOwnerChunk.md) | [`SplitChunk`](../interfaces/SplitChunk.md)

##### stamp?

Postage batch ID to stamp the chunk with, or an envelope created with
`bee.createEnvelope` or a `Stamper`. Defaults to the stream's `postageBatchId`.

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](BatchId.md) | [`EnvelopeWithBatchId`](../interfaces/EnvelopeWithBatchId.md)

#### Returns

`Promise`\<`void`\>

#### Throws

[ChunkStreamError](ChunkStreamError.md) when the node answers with a status other than `OK`.
