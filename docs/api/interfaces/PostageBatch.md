# Interface: PostageBatch

Defined in: [bee-js/src/types/index.ts:618](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L618)

## Properties

### amount

> **amount**: [`NumberString`](../type-aliases/NumberString.md)

Defined in: [bee-js/src/types/index.ts:632](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L632)

***

### batchID

> **batchID**: [`BatchId`](../classes/BatchId.md)

Defined in: [bee-js/src/types/index.ts:619](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L619)

***

### blockNumber

> **blockNumber**: `number`

Defined in: [bee-js/src/types/index.ts:634](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L634)

***

### bucketDepth

> **bucketDepth**: `number`

Defined in: [bee-js/src/types/index.ts:633](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L633)

***

### depth

> **depth**: `number`

Defined in: [bee-js/src/types/index.ts:631](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L631)

***

### duration

> **duration**: [`Duration`](../classes/Duration.md)

Defined in: [bee-js/src/types/index.ts:639](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L639)

Estimated time until the batch expires

***

### immutableFlag

> **immutableFlag**: `boolean`

Defined in: [bee-js/src/types/index.ts:635](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L635)

***

### label

> **label**: `string`

Defined in: [bee-js/src/types/index.ts:630](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L630)

***

### remainingSize

> **remainingSize**: [`Size`](../classes/Size.md)

Defined in: [bee-js/src/types/index.ts:655](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L655)

Estimated remaining size

***

### size

> **size**: [`Size`](../classes/Size.md)

Defined in: [bee-js/src/types/index.ts:651](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L651)

Effective size

***

### theoreticalSize

> **theoreticalSize**: [`Size`](../classes/Size.md)

Defined in: [bee-js/src/types/index.ts:659](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L659)

Theoretical size in bytes

***

### usable

> **usable**: `boolean`

Defined in: [bee-js/src/types/index.ts:629](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L629)

***

### usage

> **usage**: `number`

Defined in: [bee-js/src/types/index.ts:643](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L643)

A floating point number from 0 to 1, where 0 is no usage, 1 is full usage.

***

### usageText

> **usageText**: `string`

Defined in: [bee-js/src/types/index.ts:647](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L647)

Human readable usage text, like "50%" or "100%", no fractions

***

### utilization

> **utilization**: `number`

Defined in: [bee-js/src/types/index.ts:628](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L628)

Represents how much of the batch is used up.

Max utilization = `2 ** (depth - bucketDepth)`

Since the smallest depth is 17, and one batch has 65,536 buckets, and one chunk is 4,096 bytes,
the 512MB theoretical max size for the smallest stamp comes from `2 * 65536 * 4096 = 512MB`

## Methods

### calculateRemainingSize()

> **calculateRemainingSize**(`encryption`, `redundancyLevel`): [`Size`](../classes/Size.md)

Defined in: [bee-js/src/types/index.ts:669](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L669)

Calculates the remaining size of data that can be uploaded with this postage batch
based on whether encryption is used and the desired redundancy level.

#### Parameters

##### encryption

`boolean`

##### redundancyLevel

[`RedundancyLevel`](../enumerations/RedundancyLevel.md)

#### Returns

[`Size`](../classes/Size.md)

***

### calculateSize()

> **calculateSize**(`encryption`, `redundancyLevel`): [`Size`](../classes/Size.md)

Defined in: [bee-js/src/types/index.ts:664](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L664)

Calculates the effective size of data that can be uploaded with this postage batch
based on whether encryption is used and the desired redundancy level.

#### Parameters

##### encryption

`boolean`

##### redundancyLevel

[`RedundancyLevel`](../enumerations/RedundancyLevel.md)

#### Returns

[`Size`](../classes/Size.md)
