# Class: ActReference

Defined in: [core-sdk/src/act/act-reference.ts:13](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/act/act-reference.ts#L13)

A reference published under an ACT: legacy (32 or 64 bytes) or version 1 (`Enc(ref) ‖ nonce ‖ version byte`, 81 bytes).

## Extends

- [`Bytes`](Bytes.md)

## Constructors

### Constructor

> **new ActReference**(`bytes`): `ActReference`

Defined in: [core-sdk/src/act/act-reference.ts:20](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/act/act-reference.ts#L20)

#### Parameters

##### bytes

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`Bytes`](Bytes.md)

#### Returns

`ActReference`

#### Overrides

[`Bytes`](Bytes.md).[`constructor`](Bytes.md#constructor)

## Properties

### body

> `readonly` **body**: `Uint8Array`

Defined in: [core-sdk/src/act/act-reference.ts:17](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/act/act-reference.ts#L17)

***

### length

> `readonly` **length**: `number`

Defined in: [core-sdk/src/bytes/bytes.ts:24](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bytes/bytes.ts#L24)

#### Inherited from

[`Bytes`](Bytes.md).[`length`](Bytes.md#length)

***

### nonce

> `readonly` **nonce**: `Uint8Array`\<`ArrayBufferLike`\> \| `null`

Defined in: [core-sdk/src/act/act-reference.ts:18](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/act/act-reference.ts#L18)

***

### version

> `readonly` **version**: `number`

Defined in: [core-sdk/src/act/act-reference.ts:16](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/act/act-reference.ts#L16)

***

### LENGTH

> `readonly` `static` **LENGTH**: `number`

Defined in: [core-sdk/src/act/act-reference.ts:14](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/act/act-reference.ts#L14)

## Methods

### equals()

> **equals**(`other`): `boolean`

Defined in: [core-sdk/src/bytes/bytes.ts:180](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bytes/bytes.ts#L180)

Byte-wise equality against another Bytes instance, raw bytes, or hex string.

#### Parameters

##### other

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`Bytes`](Bytes.md)

#### Returns

`boolean`

#### Inherited from

[`Bytes`](Bytes.md).[`equals`](Bytes.md#equals)

***

### isLegacy()

> **isLegacy**(): `boolean`

Defined in: [core-sdk/src/act/act-reference.ts:68](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/act/act-reference.ts#L68)

#### Returns

`boolean`

***

### offset()

> **offset**(`index`): `Uint8Array`

Defined in: [core-sdk/src/bytes/bytes.ts:117](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bytes/bytes.ts#L117)

Returns a copy of the bytes from `index` to the end.

#### Parameters

##### index

`number`

#### Returns

`Uint8Array`

#### Inherited from

[`Bytes`](Bytes.md).[`offset`](Bytes.md#offset)

***

### parsePayloadAsJson()

> **parsePayloadAsJson**(): `unknown`

Defined in: [core-sdk/src/bytes/bytes.ts:166](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bytes/bytes.ts#L166)

Parses the bytes as UTF-8 JSON.

#### Returns

`unknown`

#### Inherited from

[`Bytes`](Bytes.md).[`parsePayloadAsJson`](Bytes.md#parsepayloadasjson)

***

### represent()

> **represent**(): `string`

Defined in: [core-sdk/src/bytes/bytes.ts:187](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bytes/bytes.ts#L187)

Human-readable representation, used by debuggers/loggers. Same as [toHex](Bytes.md#tohex).

#### Returns

`string`

#### Inherited from

[`Bytes`](Bytes.md).[`represent`](Bytes.md#represent)

***

### toBase32()

> **toBase32**(): `string`

Defined in: [core-sdk/src/bytes/bytes.ts:145](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bytes/bytes.ts#L145)

Encodes as a padded base32 string.

#### Returns

`string`

#### Inherited from

[`Bytes`](Bytes.md).[`toBase32`](Bytes.md#tobase32)

***

### toBase64()

> **toBase64**(): `string`

Defined in: [core-sdk/src/bytes/bytes.ts:138](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bytes/bytes.ts#L138)

Encodes as a padded base64 string.

#### Returns

`string`

#### Inherited from

[`Bytes`](Bytes.md).[`toBase64`](Bytes.md#tobase64)

***

### toHex()

> **toHex**(): `string`

Defined in: [core-sdk/src/bytes/bytes.ts:131](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bytes/bytes.ts#L131)

Encodes as a lowercase hex string, with no `0x` prefix.

#### Returns

`string`

#### Inherited from

[`Bytes`](Bytes.md).[`toHex`](Bytes.md#tohex)

***

### toJSON()

> **toJSON**(): `string`

Defined in: [core-sdk/src/bytes/bytes.ts:173](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bytes/bytes.ts#L173)

Serialized as its hex string by `JSON.stringify`.

#### Returns

`string`

#### Inherited from

[`Bytes`](Bytes.md).[`toJSON`](Bytes.md#tojson)

***

### toString()

> **toString**(): `string`

Defined in: [core-sdk/src/bytes/bytes.ts:152](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bytes/bytes.ts#L152)

Same as [toHex](Bytes.md#tohex).

#### Returns

`string`

#### Inherited from

[`Bytes`](Bytes.md).[`toString`](Bytes.md#tostring)

***

### toUint8Array()

> **toUint8Array**(): `Uint8Array`

Defined in: [core-sdk/src/bytes/bytes.ts:124](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bytes/bytes.ts#L124)

Returns a copy of the underlying bytes.

#### Returns

`Uint8Array`

#### Inherited from

[`Bytes`](Bytes.md).[`toUint8Array`](Bytes.md#touint8array)

***

### toUtf8()

> **toUtf8**(): `string`

Defined in: [core-sdk/src/bytes/bytes.ts:159](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bytes/bytes.ts#L159)

Decodes the bytes as UTF-8 text.

#### Returns

`string`

#### Inherited from

[`Bytes`](Bytes.md).[`toUtf8`](Bytes.md#toutf8)

***

### concat()

> `static` **concat**(...`arrays`): `Uint8Array`

Defined in: [core-sdk/src/bytes/bytes.ts:82](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bytes/bytes.ts#L82)

Concatenates any number of byte arrays (or Bytes instances) into one new array.

#### Parameters

##### arrays

...(`Uint8Array`\<`ArrayBufferLike`\> \| [`Bytes`](Bytes.md))[]

#### Returns

`Uint8Array`

#### Inherited from

[`Bytes`](Bytes.md).[`concat`](Bytes.md#concat)

***

### fromSlice()

> `static` **fromSlice**(`bytes`, `start`, `length?`): [`Bytes`](Bytes.md)

Defined in: [core-sdk/src/bytes/bytes.ts:107](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bytes/bytes.ts#L107)

Wraps a slice of `bytes` starting at `start`, running to the end unless
`length` is given.

#### Parameters

##### bytes

`Uint8Array`

##### start

`number`

##### length?

`number`

#### Returns

[`Bytes`](Bytes.md)

#### Inherited from

[`Bytes`](Bytes.md).[`fromSlice`](Bytes.md#fromslice)

***

### fromUtf8()

> `static` **fromUtf8**(`utf8`): [`Bytes`](Bytes.md)

Defined in: [core-sdk/src/bytes/bytes.ts:99](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bytes/bytes.ts#L99)

Wraps the UTF-8 encoding of a string.

#### Parameters

##### utf8

`string`

#### Returns

[`Bytes`](Bytes.md)

#### Inherited from

[`Bytes`](Bytes.md).[`fromUtf8`](Bytes.md#fromutf8)

***

### keccak256()

> `static` **keccak256**(`bytes`): [`Bytes`](Bytes.md)

Defined in: [core-sdk/src/bytes/bytes.ts:75](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/bytes/bytes.ts#L75)

Hashes `bytes` with keccak256 and wraps the 32-byte digest.

#### Parameters

##### bytes

`string` | `ArrayBuffer` | `Uint8Array`\<`ArrayBufferLike`\> | [`Bytes`](Bytes.md)

#### Returns

[`Bytes`](Bytes.md)

#### Inherited from

[`Bytes`](Bytes.md).[`keccak256`](Bytes.md#keccak256)

***

### seal()

> `static` **seal**(`encryptedReference`, `nonce`): `ActReference`

Defined in: [core-sdk/src/act/act-reference.ts:54](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/act/act-reference.ts#L54)

#### Parameters

##### encryptedReference

`Uint8Array`

##### nonce

`Uint8Array`

#### Returns

`ActReference`
