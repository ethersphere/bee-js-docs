# Interface: BeeOptions

Defined in: [bee-js/src/types/index.ts:72](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L72)

Options for the Bee client which affect all method calls *(unless overridden in the method call itself)*.

Extends `BeeRequestOptions`, which allows configuring the HTTP client behavior,
such as `timeout`, additional `headers`, custom `httpAgent`, etc.

## Extends

- [`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

## Properties

### baseURL?

> `optional` **baseURL**: `string`

Defined in: [bee-js/src/types/index.ts:56](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L56)

#### Inherited from

`BeeRequestOptions.baseURL`

***

### endlesslyRetry?

> `optional` **endlesslyRetry**: `boolean`

Defined in: [bee-js/src/types/index.ts:62](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L62)

#### Inherited from

`BeeRequestOptions.endlesslyRetry`

***

### headers?

> `optional` **headers**: `Record`\<`string`, `string`\>

Defined in: [bee-js/src/types/index.ts:58](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L58)

#### Inherited from

`BeeRequestOptions.headers`

***

### httpAgent?

> `optional` **httpAgent**: `unknown`

Defined in: [bee-js/src/types/index.ts:60](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L60)

#### Inherited from

`BeeRequestOptions.httpAgent`

***

### httpsAgent?

> `optional` **httpsAgent**: `unknown`

Defined in: [bee-js/src/types/index.ts:61](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L61)

#### Inherited from

`BeeRequestOptions.httpsAgent`

***

### network?

> `optional` **network**: `"gnosis"` \| `"sepolia"`

Defined in: [bee-js/src/types/index.ts:91](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L91)

Network on which the Bee node is running.

This is currently used to determine block time for postage batch time-to-live (TTL) calculations.
The block time for `gnosis` is `5` seconds, and for `sepolia` it is `15` seconds.

Default value is `gnosis`.

***

### onRequest()?

> `optional` **onRequest**: (`request`) => `void`

Defined in: [bee-js/src/types/index.ts:59](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L59)

#### Parameters

##### request

[`BeeRequest`](BeeRequest.md)

#### Returns

`void`

#### Inherited from

`BeeRequestOptions.onRequest`

***

### signal?

> `optional` **signal**: `AbortSignal`

Defined in: [bee-js/src/types/index.ts:63](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L63)

#### Inherited from

`BeeRequestOptions.signal`

***

### signer?

> `optional` **signer**: `string` \| `Uint8Array`\<`ArrayBufferLike`\> \| [`PrivateKey`](../classes/PrivateKey.md)

Defined in: [bee-js/src/types/index.ts:81](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L81)

Default signer (a private key) used for signing.

Mainly used in single-owner chunk (SOC) related operations, and consequently in feeds.

If not provided, methods such as `makeFeedWriter` and `makeSOCWriter`
must be provided with a private key in their respective function calls.

***

### timeout?

> `optional` **timeout**: `number`

Defined in: [bee-js/src/types/index.ts:57](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L57)

#### Inherited from

`BeeRequestOptions.timeout`
