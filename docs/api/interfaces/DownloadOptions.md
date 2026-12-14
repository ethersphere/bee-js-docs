# Interface: DownloadOptions

Defined in: [bee-js/src/types/index.ts:222](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L222)

## Properties

### actHistoryAddress?

> `optional` **actHistoryAddress**: `string` \| `Uint8Array`\<`ArrayBufferLike`\> \| [`Reference`](../classes/Reference.md)

Defined in: [bee-js/src/types/index.ts:246](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L246)

***

### actPublisher?

> `optional` **actPublisher**: `string` \| `Uint8Array`\<`ArrayBufferLike`\> \| [`PublicKey`](../classes/PublicKey.md)

Defined in: [bee-js/src/types/index.ts:244](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L244)

***

### actTimestamp?

> `optional` **actTimestamp**: `string` \| `number`

Defined in: [bee-js/src/types/index.ts:248](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L248)

***

### fallback?

> `optional` **fallback**: `boolean`

Defined in: [bee-js/src/types/index.ts:235](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L235)

Specify if the retrieve strategies (chunk prefetching on redundant data) are used in a fallback cascade. The default is true.

Only applicable for erasure coded data.

***

### redundancyStrategy?

> `optional` **redundancyStrategy**: [`RedundancyStrategy`](../enumerations/RedundancyStrategy.md)

Defined in: [bee-js/src/types/index.ts:228](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L228)

Specify the retrieve strategy on redundant data.

Only applicable for erasure coded data.

***

### timeoutMs?

> `optional` **timeoutMs**: `number`

Defined in: [bee-js/src/types/index.ts:242](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L242)

Specify the timeout for chunk retrieval. The default is 30 seconds.

This is not the timeout for the whole download operation, but rather for each chunk retrieval.
