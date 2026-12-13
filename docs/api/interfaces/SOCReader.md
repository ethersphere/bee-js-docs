# Interface: SOCReader

Defined in: [bee-js/src/types/index.ts:578](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/types/index.ts#L578)

Interface for downloading single owner chunks

## Extended by

- [`SOCWriter`](SOCWriter.md)

## Properties

### download()

> **download**: (`identifier`) => `Promise`\<[`SingleOwnerChunk`](SingleOwnerChunk.md)\>

Defined in: [bee-js/src/types/index.ts:585](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/types/index.ts#L585)

Downloads a single owner chunk

#### Parameters

##### identifier

The identifier of the chunk

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`Identifier`](../classes/Identifier.md)

#### Returns

`Promise`\<[`SingleOwnerChunk`](SingleOwnerChunk.md)\>

***

### owner

> `readonly` **owner**: [`EthAddress`](../classes/EthAddress.md)

Defined in: [bee-js/src/types/index.ts:579](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/types/index.ts#L579)
