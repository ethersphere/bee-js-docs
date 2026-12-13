# Class: Grantee

Defined in: [bee-js/src/modules/grantee.ts:12](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/grantee.ts#L12)

Grantee (access control) operations.

Accessed as `bee.grantee`.

## Constructors

### Constructor

> **new Grantee**(`context`): `Grantee`

Defined in: [bee-js/src/modules/grantee.ts:13](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/grantee.ts#L13)

#### Parameters

##### context

`BeeContext`

#### Returns

`Grantee`

## Methods

### create()

> **create**(`postageBatchId`, `grantees`, `requestOptions?`): `Promise`\<[`GranteesResult`](../interfaces/GranteesResult.md)\>

Defined in: [bee-js/src/modules/grantee.ts:22](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/grantee.ts#L22)

Creates grantees for a postage batch.

#### Parameters

##### postageBatchId

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md)

##### grantees

Public keys of the grantees.

`string`[] | `Uint8Array`\<`ArrayBufferLike`\>[] | [`PublicKey`](../classes/PublicKey.md)[]

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`GranteesResult`](../interfaces/GranteesResult.md)\>

***

### get()

> **get**(`reference`, `requestOptions?`): `Promise`\<[`GetGranteesResult`](../interfaces/GetGranteesResult.md)\>

Defined in: [bee-js/src/modules/grantee.ts:39](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/grantee.ts#L39)

Retrieves the grantees for a given reference.

#### Parameters

##### reference

The reference.

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`ActReference`](../classes/ActReference.md) | [`Reference`](../classes/Reference.md)

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`GetGranteesResult`](../interfaces/GetGranteesResult.md)\>

***

### patch()

> **patch**(`postageBatchId`, `reference`, `history`, `grantees`, `requestOptions?`): `Promise`\<[`GranteesResult`](../interfaces/GranteesResult.md)\>

Defined in: [bee-js/src/modules/grantee.ts:57](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/grantee.ts#L57)

Updates the grantees of a specific reference and history.

#### Parameters

##### postageBatchId

The ID of the postage batch.

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md)

##### reference

The reference.

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`ActReference`](../classes/ActReference.md) | [`Reference`](../classes/Reference.md)

##### history

The history.

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`Reference`](../classes/Reference.md)

##### grantees

The grantees to add and/or revoke.

###### add?

`string`[] \| `Uint8Array`\<`ArrayBufferLike`\>[] \| [`PublicKey`](../classes/PublicKey.md)[]

###### revoke?

`string`[] \| `Uint8Array`\<`ArrayBufferLike`\>[] \| [`PublicKey`](../classes/PublicKey.md)[]

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`GranteesResult`](../interfaces/GranteesResult.md)\>
