# Interface: BpsPublishOptions

Defined in: [bee-js/src/types/index.ts:481](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L481)

## Properties

### broker

> **broker**: `string` \| `Uint8Array`\<`ArrayBufferLike`\> \| [`PeerAddress`](../classes/PeerAddress.md)

Defined in: [bee-js/src/types/index.ts:482](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L482)

***

### heartbeat?

> `optional` **heartbeat**: `number`

Defined in: [bee-js/src/types/index.ts:490](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L490)

Resends the AUTH at this interval (ms) so the broker keeps an idle channel alive.

***

### index?

> `optional` **index**: `bigint`

Defined in: [bee-js/src/types/index.ts:485](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L485)

***

### position?

> `optional` **position**: [`BpsPosition`](../classes/BpsPosition.md)

Defined in: [bee-js/src/types/index.ts:491](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L491)

***

### roster?

> `optional` **roster**: (`string` \| `Uint8Array`\<`ArrayBufferLike`\> \| [`EthAddress`](../classes/EthAddress.md))[]

Defined in: [bee-js/src/types/index.ts:488](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L488)

Principal only: the current roster, re-published right after authenticating.

***

### rosterIndex?

> `optional` **rosterIndex**: `bigint`

Defined in: [bee-js/src/types/index.ts:486](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L486)

***

### signal?

> `optional` **signal**: `AbortSignal`

Defined in: [bee-js/src/types/index.ts:493](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L493)

***

### signer?

> `optional` **signer**: `string` \| `Uint8Array`\<`ArrayBufferLike`\> \| [`PrivateKey`](../classes/PrivateKey.md)

Defined in: [bee-js/src/types/index.ts:484](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L484)

Defaults to the Bee instance signer; its address is the stream's owner.

***

### verify?

> `optional` **verify**: `boolean`

Defined in: [bee-js/src/types/index.ts:492](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L492)
