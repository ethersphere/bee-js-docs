# Type Alias: BeeRequestOptions

> **BeeRequestOptions** = `object`

Defined in: [bee-js/src/types/index.ts:55](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L55)

Behavior of the HTTP client, such as `timeout`, additional `headers`, custom `httpAgent`, etc.

## Extended by

- [`BeeOptions`](../interfaces/BeeOptions.md)

## Properties

### baseURL?

> `optional` **baseURL**: `string`

Defined in: [bee-js/src/types/index.ts:56](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L56)

***

### endlesslyRetry?

> `optional` **endlesslyRetry**: `boolean`

Defined in: [bee-js/src/types/index.ts:62](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L62)

***

### headers?

> `optional` **headers**: `Record`\<`string`, `string`\>

Defined in: [bee-js/src/types/index.ts:58](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L58)

***

### httpAgent?

> `optional` **httpAgent**: `unknown`

Defined in: [bee-js/src/types/index.ts:60](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L60)

***

### httpsAgent?

> `optional` **httpsAgent**: `unknown`

Defined in: [bee-js/src/types/index.ts:61](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L61)

***

### onRequest()?

> `optional` **onRequest**: (`request`) => `void`

Defined in: [bee-js/src/types/index.ts:59](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L59)

#### Parameters

##### request

[`BeeRequest`](../interfaces/BeeRequest.md)

#### Returns

`void`

***

### signal?

> `optional` **signal**: `AbortSignal`

Defined in: [bee-js/src/types/index.ts:63](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L63)

***

### timeout?

> `optional` **timeout**: `number`

Defined in: [bee-js/src/types/index.ts:57](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L57)
