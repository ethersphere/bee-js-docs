# Class: Chunk

Defined in: [bee-js/src/modules/chunk.ts:16](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/chunk.ts#L16)

Chunk operations backed by the `/chunks` endpoint.

Accessed as `bee.chunk`.

## Constructors

### Constructor

> **new Chunk**(`context`): `Chunk`

Defined in: [bee-js/src/modules/chunk.ts:17](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/chunk.ts#L17)

#### Parameters

##### context

`BeeContext`

#### Returns

`Chunk`

## Methods

### download()

> **download**(`reference`, `options?`, `requestOptions?`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [bee-js/src/modules/chunk.ts:68](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/chunk.ts#L68)

Downloads a chunk as a `Uint8Array`.

#### Parameters

##### reference

Bee chunk reference in hex string (either 64 or 128 chars long) or ENS domain.

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`Reference`](../classes/Reference.md)

##### options?

[`DownloadOptions`](../interfaces/DownloadOptions.md)

Options that affects the request behavior

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

***

### openStream()

> **openStream**(`options?`, `requestOptions?`): `Promise`\<[`ChunkStream`](../classes/ChunkStream.md)\>

Defined in: [bee-js/src/modules/chunk.ts:106](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/chunk.ts#L106)

Opens a WebSocket stream to the node's `/chunks/stream` endpoint, over which chunk downloads
and uploads are pipelined on one connection. Requires Bee 2.8.4 or newer.

Uploads on the stream are always direct: [ChunkStream.put](../classes/ChunkStream.md#put) resolves once the node has
pushed the chunk to the network.

In browsers, the `headers` of the request options are not sent, because browsers cannot set
WebSocket headers.

#### Parameters

##### options?

[`ChunkStreamOptions`](../interfaces/ChunkStreamOptions.md)

Default batch for uploads, caching, and how many requests may wait for a reply.

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for the connection request, such as headers (Node.js only).

#### Returns

`Promise`\<[`ChunkStream`](../classes/ChunkStream.md)\>

#### Example

```ts
const stream = await bee.chunk.openStream({ postageBatchId })

await stream.put(chunk)
const data = await stream.get(chunk.address)

await stream.close()
```

#### Throws

BeeError when the node does not support the stream protocol.

***

### upload()

> **upload**(`stamp`, `data`, `options?`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`Reference`](../classes/Reference.md)\>\>

Defined in: [bee-js/src/modules/chunk.ts:29](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/chunk.ts#L29)

Uploads a chunk to the network.

Chunks uploaded with this method should be retrieved with [download](#download).

#### Parameters

##### stamp

Postage Batch ID or an Envelope created with the `bee.createEnvelope` method.

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md) | [`EnvelopeWithBatchId`](../interfaces/EnvelopeWithBatchId.md)

##### data

Raw chunk to be uploaded (Content Addressed Chunk or Single Owner Chunk)

`Uint8Array`\<`ArrayBufferLike`\> | [`Chunk`](../interfaces/Chunk.md) | [`SingleOwnerChunk`](../interfaces/SingleOwnerChunk.md)

##### options?

[`ChunkUploadOptions`](../interfaces/ChunkUploadOptions.md)

Additional options like tag, encryption, pinning, content-type and request options

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`Reference`](../classes/Reference.md)\>\>
