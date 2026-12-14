# Interface: BpsSubscribeOptions

Defined in: [bee-js/src/types/index.ts:472](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L472)

## Properties

### broker

> **broker**: `string` \| `Uint8Array`\<`ArrayBufferLike`\> \| [`PeerAddress`](../classes/PeerAddress.md)

Defined in: [bee-js/src/types/index.ts:473](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L473)

***

### owner?

> `optional` **owner**: `string` \| `Uint8Array`\<`ArrayBufferLike`\> \| [`EthAddress`](../classes/EthAddress.md)

Defined in: [bee-js/src/types/index.ts:475](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L475)

Omit to only listen; must not be the principal. A rostered seat may later publish on the same stream.

***

### position?

> `optional` **position**: [`BpsPosition`](../classes/BpsPosition.md)

Defined in: [bee-js/src/types/index.ts:476](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L476)

***

### verify?

> `optional` **verify**: `boolean`

Defined in: [bee-js/src/types/index.ts:478](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L478)

Re-verify every chunk's signature locally instead of trusting the node.
