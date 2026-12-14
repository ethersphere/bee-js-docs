# Class: ChunkSplitter

Defined in: [core-sdk/src/chunk/chunk-splitter.ts:24](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/chunk/chunk-splitter.ts#L24)

Splits data into ready-to-upload chunks, including parity chunks, the root chunk and its replicas.

## Constructors

### Constructor

> **new ChunkSplitter**(`__namedParameters?`): `ChunkSplitter`

Defined in: [core-sdk/src/chunk/chunk-splitter.ts:31](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/chunk/chunk-splitter.ts#L31)

#### Parameters

##### \_\_namedParameters?

[`ChunkSplitterOptions`](../interfaces/ChunkSplitterOptions.md)

#### Returns

`ChunkSplitter`

## Methods

### append()

> **append**(`data`): `Promise`\<`void`\>

Defined in: [core-sdk/src/chunk/chunk-splitter.ts:78](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/chunk/chunk-splitter.ts#L78)

#### Parameters

##### data

`Uint8Array`

#### Returns

`Promise`\<`void`\>

***

### finalize()

> **finalize**(): `Promise`\<[`Reference`](Reference.md)\>

Defined in: [core-sdk/src/chunk/chunk-splitter.ts:83](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/chunk/chunk-splitter.ts#L83)

#### Returns

`Promise`\<[`Reference`](Reference.md)\>

***

### encryptedRoot()

> `static` **encryptedRoot**(`data`): `Promise`\<\{ `address`: [`Reference`](Reference.md); `key`: `Uint8Array`; \}\>

Defined in: [core-sdk/src/chunk/chunk-splitter.ts:69](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/chunk/chunk-splitter.ts#L69)

Returns the encrypted root address and key of `data` without emitting any chunks.

#### Parameters

##### data

`Uint8Array`

#### Returns

`Promise`\<\{ `address`: [`Reference`](Reference.md); `key`: `Uint8Array`; \}\>

***

### root()

> `static` **root**(`data`): `Promise`\<[`ChunkBuilder`](ChunkBuilder.md)\>

Defined in: [core-sdk/src/chunk/chunk-splitter.ts:59](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/chunk/chunk-splitter.ts#L59)

Returns the unencrypted root chunk of `data` without emitting any chunks.

#### Parameters

##### data

`Uint8Array`

#### Returns

`Promise`\<[`ChunkBuilder`](ChunkBuilder.md)\>

***

### split()

> `static` **split**(`data`, `options?`): `Promise`\<[`Reference`](Reference.md)\>

Defined in: [core-sdk/src/chunk/chunk-splitter.ts:49](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/chunk/chunk-splitter.ts#L49)

#### Parameters

##### data

`Uint8Array`

##### options?

[`ChunkSplitterOptions`](../interfaces/ChunkSplitterOptions.md)

#### Returns

`Promise`\<[`Reference`](Reference.md)\>
