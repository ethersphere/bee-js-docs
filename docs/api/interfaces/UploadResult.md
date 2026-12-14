---
title: 'Interface: UploadResult<R>'
---

# Interface: UploadResult\<R\>

Defined in: [bee-js/src/types/index.ts:110](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L110)

Result of upload calls.

## Type Parameters

### R

`R` *extends* [`Reference`](../classes/Reference.md) \| [`ActReference`](../classes/ActReference.md) = [`Reference`](../classes/Reference.md)

## Properties

### encryptionForced

> **encryptionForced**: `boolean`

Defined in: [bee-js/src/types/index.ts:129](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L129)

True when Bee encrypted the upload although `encrypt` was not set, as it does for every ACT upload.

***

### historyAddress

> **historyAddress**: [`Optional`](../classes/Optional.md)\<[`Reference`](../classes/Reference.md)\>

Defined in: [bee-js/src/types/index.ts:124](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L124)

History address of the uploaded data with ACT.

***

### reference

> **reference**: `R`

Defined in: [bee-js/src/types/index.ts:114](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L114)

Reference of the uploaded data. Uploads with `act: true` return an [ActReference](../classes/ActReference.md).

***

### tagUid?

> `optional` **tagUid**: `number`

Defined in: [bee-js/src/types/index.ts:119](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L119)

Automatically created tag's UID.
