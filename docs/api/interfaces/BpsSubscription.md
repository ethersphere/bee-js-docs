# Interface: BpsSubscription

Defined in: [bee-js/src/types/index.ts:441](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L441)

## Properties

### cancel()

> **cancel**: () => `void`

Defined in: [bee-js/src/types/index.ts:446](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L446)

#### Returns

`void`

***

### position

> `readonly` **position**: [`BpsPosition`](../classes/BpsPosition.md)

Defined in: [bee-js/src/types/index.ts:445](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L445)

Pass as `position` to a later subscription to resume where this one stopped.

***

### principal

> `readonly` **principal**: [`EthAddress`](../classes/EthAddress.md)

Defined in: [bee-js/src/types/index.ts:442](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L442)

***

### topic

> `readonly` **topic**: [`Topic`](../classes/Topic.md)

Defined in: [bee-js/src/types/index.ts:443](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L443)
