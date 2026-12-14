# Class: ChunkBuilder

Defined in: [core-sdk/src/chunk/builder.ts:13](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/chunk/builder.ts#L13)

A chunk (up to 4096 bytes of payload) being filled in by a ChunkSplitter,
before it's sealed. Unlike the immutable CAC [Chunk](../interfaces/Chunk.md), this is a
mutable buffer - only `hash()`/`encryptedHash()`/`build()` finalize it.

## Constructors

### Constructor

> **new ChunkBuilder**(`span?`): `ChunkBuilder`

Defined in: [core-sdk/src/chunk/builder.ts:17](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/chunk/builder.ts#L17)

#### Parameters

##### span?

`bigint`

#### Returns

`ChunkBuilder`

## Properties

### span

> **span**: `bigint`

Defined in: [core-sdk/src/chunk/builder.ts:14](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/chunk/builder.ts#L14)

***

### writer

> **writer**: `Uint8ArrayWriter`

Defined in: [core-sdk/src/chunk/builder.ts:15](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/chunk/builder.ts#L15)

## Methods

### build()

> **build**(): `Uint8Array`

Defined in: [core-sdk/src/chunk/builder.ts:25](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/chunk/builder.ts#L25)

Returns the raw chunk bytes: 8-byte span || 4096-byte payload buffer.

#### Returns

`Uint8Array`

***

### encryptedHash()

> **encryptedHash**(`key?`): `object`

Defined in: [core-sdk/src/chunk/builder.ts:40](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/chunk/builder.ts#L40)

Encrypts this chunk with `key` (generating a random one if omitted) and
returns the resulting address, the key used and the encrypted span || payload.

#### Parameters

##### key?

`Uint8Array`\<`ArrayBufferLike`\>

#### Returns

`object`

##### address

> **address**: [`Reference`](Reference.md)

##### data

> **data**: `Uint8Array`

##### key

> **key**: `Uint8Array`

***

### hash()

> **hash**(): [`Reference`](Reference.md)

Defined in: [core-sdk/src/chunk/builder.ts:32](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/chunk/builder.ts#L32)

Computes the unencrypted BMT address of this chunk.

#### Returns

[`Reference`](Reference.md)
