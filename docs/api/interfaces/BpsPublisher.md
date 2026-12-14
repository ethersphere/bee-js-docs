# Interface: BpsPublisher

Defined in: [bee-js/src/types/index.ts:449](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L449)

## Properties

### cancel()

> **cancel**: () => `void`

Defined in: [bee-js/src/types/index.ts:462](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L462)

#### Returns

`void`

***

### challenge

> `readonly` **challenge**: [`Bytes`](../classes/Bytes.md)

Defined in: [bee-js/src/types/index.ts:454](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L454)

***

### end()

> **end**: () => `void`

Defined in: [bee-js/src/types/index.ts:461](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L461)

#### Returns

`void`

***

### nextIndex

> `readonly` **nextIndex**: `bigint`

Defined in: [bee-js/src/types/index.ts:457](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L457)

Persist and pass back as `index` when reconnecting: indexes must never be reused.

***

### nextRosterIndex

> `readonly` **nextRosterIndex**: `bigint`

Defined in: [bee-js/src/types/index.ts:458](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L458)

***

### owner

> `readonly` **owner**: [`EthAddress`](../classes/EthAddress.md)

Defined in: [bee-js/src/types/index.ts:453](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L453)

The signer's address: the principal, or a rostered seat.

***

### position

> `readonly` **position**: [`BpsPosition`](../classes/BpsPosition.md)

Defined in: [bee-js/src/types/index.ts:455](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L455)

***

### principal

> `readonly` **principal**: [`EthAddress`](../classes/EthAddress.md)

Defined in: [bee-js/src/types/index.ts:450](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L450)

***

### send()

> **send**: (`data`) => `bigint`

Defined in: [bee-js/src/types/index.ts:459](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L459)

#### Parameters

##### data

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`Bytes`](../classes/Bytes.md)

#### Returns

`bigint`

***

### setRoster()

> **setRoster**: (`publishers`) => `bigint`

Defined in: [bee-js/src/types/index.ts:460](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L460)

#### Parameters

##### publishers

(`string` \| `Uint8Array`\<`ArrayBufferLike`\> \| [`EthAddress`](../classes/EthAddress.md))[]

#### Returns

`bigint`

***

### topic

> `readonly` **topic**: [`Topic`](../classes/Topic.md)

Defined in: [bee-js/src/types/index.ts:451](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L451)
