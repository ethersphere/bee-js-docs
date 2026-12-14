# Interface: BpsCloseEvent

Defined in: [bee-js/src/types/index.ts:434](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L434)

## Properties

### code

> `readonly` **code**: `number`

Defined in: [bee-js/src/types/index.ts:435](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L435)

***

### ended

> `readonly` **ended**: `boolean`

Defined in: [bee-js/src/types/index.ts:438](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L438)

True when the principal ended the channel (`BpsCloseCode.EndOfStream`); do not resubscribe.

***

### reason

> `readonly` **reason**: `string`

Defined in: [bee-js/src/types/index.ts:436](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L436)
