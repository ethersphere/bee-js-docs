# Class: BpsPosition

Defined in: [core-sdk/src/bps/position.ts:13](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bps/position.ts#L13)

## Constructors

### Constructor

> **new BpsPosition**(`owner`, `options?`): `BpsPosition`

Defined in: [core-sdk/src/bps/position.ts:20](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bps/position.ts#L20)

#### Parameters

##### owner

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`EthAddress`](EthAddress.md)

##### options?

`BpsPositionOptions`

#### Returns

`BpsPosition`

## Accessors

### ended

#### Get Signature

> **get** **ended**(): `boolean`

Defined in: [core-sdk/src/bps/position.ts:34](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bps/position.ts#L34)

##### Returns

`boolean`

***

### roster

#### Get Signature

> **get** **roster**(): [`EthAddress`](EthAddress.md)[]

Defined in: [core-sdk/src/bps/position.ts:38](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bps/position.ts#L38)

##### Returns

[`EthAddress`](EthAddress.md)[]

***

### rosterCursor

#### Get Signature

> **get** **rosterCursor**(): `bigint`

Defined in: [core-sdk/src/bps/position.ts:42](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bps/position.ts#L42)

##### Returns

`bigint`

## Methods

### accept()

> **accept**(`delivery`): `boolean`

Defined in: [core-sdk/src/bps/position.ts:50](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bps/position.ts#L50)

#### Parameters

##### delivery

###### index

`bigint`

###### kind

`BpsKind`

###### owner

`string` \| `Uint8Array`\<`ArrayBufferLike`\> \| [`EthAddress`](EthAddress.md)

###### payload

`Uint8Array`\<`ArrayBufferLike`\> \| [`Bytes`](Bytes.md)

#### Returns

`boolean`

***

### cursor()

> **cursor**(`publisher?`): `bigint`

Defined in: [core-sdk/src/bps/position.ts:46](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bps/position.ts#L46)

#### Parameters

##### publisher?

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`EthAddress`](EthAddress.md)

#### Returns

`bigint`

***

### toQuery()

> **toQuery**(): `Record`\<`string`, `string`\>

Defined in: [core-sdk/src/bps/position.ts:87](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bps/position.ts#L87)

#### Returns

`Record`\<`string`, `string`\>
