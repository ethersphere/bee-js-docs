# Interface: PostageBatchOptions

Defined in: [bee-js/src/types/index.ts:711](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L711)

Options for creation of postage batch

## Properties

### feePriority?

> `optional` **feePriority**: `"low"` \| `"market"` \| `"aggressive"`

Defined in: [bee-js/src/types/index.ts:722](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L722)

***

### gasPrice?

> `optional` **gasPrice**: `string` \| `bigint` \| [`NumberString`](../type-aliases/NumberString.md)

Defined in: [bee-js/src/types/index.ts:720](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L720)

Sets gas price in Wei for the transaction that creates the postage batch

***

### immutableFlag?

> `optional` **immutableFlag**: `boolean`

Defined in: [bee-js/src/types/index.ts:727](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L727)

Controls whether data can be overwritten that was uploaded with this postage batch.

***

### label?

> `optional` **label**: `string`

Defined in: [bee-js/src/types/index.ts:715](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L715)

Sets label for the postage batch

***

### waitForUsable?

> `optional` **waitForUsable**: `boolean`

Defined in: [bee-js/src/types/index.ts:739](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L739)

The returned Promise will await until the purchased Postage Batch is usable.
In other word, it has to have enough block confirmations that Bee pronounce it usable.
When turned on, this significantly prolongs the creation of postage batch!

If you plan to use the stamp right away for some action with Bee (like uploading using this stamp) it is
highly recommended to use this option, otherwise you might get errors "stamp not usable" from Bee.

#### Default

```ts
true
```

***

### waitForUsableTimeout?

> `optional` **waitForUsableTimeout**: `number`

Defined in: [bee-js/src/types/index.ts:745](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L745)

When waiting for the postage stamp to become usable, this specify the timeout for the waiting.
Default: 120s
