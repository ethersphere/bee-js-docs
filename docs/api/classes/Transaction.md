# Class: Transaction

Defined in: [bee-js/src/modules/transaction.ts:19](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/transaction.ts#L19)

Pending transaction operations for the Bee node's `/transactions` queue.

Accessed as `bee.transaction`.

## Constructors

### Constructor

> **new Transaction**(`context`): `Transaction`

Defined in: [bee-js/src/modules/transaction.ts:20](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/transaction.ts#L20)

#### Parameters

##### context

`BeeContext`

#### Returns

`Transaction`

## Methods

### cancel()

> **cancel**(`transactionHash`, `gasPrice?`, `requestOptions?`): `Promise`\<[`TransactionId`](../classes/TransactionId.md)\>

Defined in: [bee-js/src/modules/transaction.ts:78](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/transaction.ts#L78)

Cancels a currently pending transaction.

#### Parameters

##### transactionHash

Hash of the transaction

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`TransactionId`](../classes/TransactionId.md)

##### gasPrice?

Optional gas price

`string` | `bigint` | [`NumberString`](../type-aliases/NumberString.md)

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`TransactionId`](../classes/TransactionId.md)\>

***

### get()

> **get**(`transactionHash`, `requestOptions?`): `Promise`\<[`TransactionInfo`](../interfaces/TransactionInfo.md)\>

Defined in: [bee-js/src/modules/transaction.ts:37](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/transaction.ts#L37)

Fetches the transaction information for a specific pending transaction.

#### Parameters

##### transactionHash

Hash of the transaction

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`TransactionId`](../classes/TransactionId.md)

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`TransactionInfo`](../interfaces/TransactionInfo.md)\>

***

### getAll()

> **getAll**(`requestOptions?`): `Promise`\<[`TransactionInfo`](../interfaces/TransactionInfo.md)[]\>

Defined in: [bee-js/src/modules/transaction.ts:27](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/transaction.ts#L27)

Fetches the list of all current pending transactions for the Bee node.

#### Parameters

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`TransactionInfo`](../interfaces/TransactionInfo.md)[]\>

***

### ~~rebroadcast()~~

> **rebroadcast**(`transactionHash`, `requestOptions?`): `Promise`\<[`TransactionId`](../classes/TransactionId.md)\>

Defined in: [bee-js/src/modules/transaction.ts:47](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/transaction.ts#L47)

#### Parameters

##### transactionHash

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`TransactionId`](../classes/TransactionId.md)

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

#### Returns

`Promise`\<[`TransactionId`](../classes/TransactionId.md)\>

#### Deprecated

Use [resend](#resend); this returns only the hash of the replacement transaction.

***

### resend()

> **resend**(`transactionHash`, `options?`, `requestOptions?`): `Promise`\<[`TransactionResendResult`](../interfaces/TransactionResendResult.md)\>

Defined in: [bee-js/src/modules/transaction.ts:55](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/transaction.ts#L55)

Replaces a pending transaction with one paying higher fees; Bee raises them by at least 15%.

#### Parameters

##### transactionHash

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`TransactionId`](../classes/TransactionId.md)

##### options?

[`TransactionResendOptions`](../interfaces/TransactionResendOptions.md)

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

#### Returns

`Promise`\<[`TransactionResendResult`](../interfaces/TransactionResendResult.md)\>
