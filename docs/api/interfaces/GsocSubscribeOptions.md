# Interface: GsocSubscribeOptions

Defined in: [bee-js/src/types/index.ts:410](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L410)

## Properties

### cacheWrappedChunk?

> `optional` **cacheWrappedChunk**: `boolean`

Defined in: [bee-js/src/types/index.ts:415](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L415)

Caches each message's wrapped chunk on the node so it can be read through the bytes endpoint.

***

### fields?

> `optional` **fields**: [`GsocField`](../type-aliases/GsocField.md)[]

Defined in: [bee-js/src/types/index.ts:412](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L412)

SOC fields concatenated into each message in this order; `payload` is variable length, so put it last.
