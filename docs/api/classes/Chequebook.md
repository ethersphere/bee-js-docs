# Class: Chequebook

Defined in: [bee-js/src/modules/chequebook.ts:18](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/chequebook.ts#L18)

Chequebook contract operations (address, balance, deposit, withdraw).

Accessed as `bee.chequebook`.

## Constructors

### Constructor

> **new Chequebook**(`context`): `Chequebook`

Defined in: [bee-js/src/modules/chequebook.ts:19](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/chequebook.ts#L19)

#### Parameters

##### context

`BeeContext`

#### Returns

`Chequebook`

## Methods

### deposit()

> **deposit**(`amount`, `gasPrice?`, `requestOptions?`): `Promise`\<[`TransactionId`](../classes/TransactionId.md)\>

Defined in: [bee-js/src/modules/chequebook.ts:46](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/chequebook.ts#L46)

Deposits tokens from the node wallet into the chequebook.

#### Parameters

##### amount

Amount of BZZ tokens to deposit. If not providing a `BZZ` instance, the amount is denoted in PLUR.

`string` | `bigint` | [`NumberString`](../type-aliases/NumberString.md) | [`BZZ`](../classes/BZZ.md)

##### gasPrice?

Gas Price in WEI for the transaction call

`string` | `bigint` | [`NumberString`](../type-aliases/NumberString.md)

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`TransactionId`](../classes/TransactionId.md)\>

***

### getAddress()

> **getAddress**(`requestOptions?`): `Promise`\<[`ChequebookAddressResponse`](../interfaces/ChequebookAddressResponse.md)\>

Defined in: [bee-js/src/modules/chequebook.ts:26](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/chequebook.ts#L26)

Gets the address of the deployed chequebook.

#### Parameters

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`ChequebookAddressResponse`](../interfaces/ChequebookAddressResponse.md)\>

***

### getBalance()

> **getBalance**(`requestOptions?`): `Promise`\<[`ChequebookBalanceResponse`](../interfaces/ChequebookBalanceResponse.md)\>

Defined in: [bee-js/src/modules/chequebook.ts:35](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/chequebook.ts#L35)

Gets the balance of the chequebook.

#### Parameters

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`ChequebookBalanceResponse`](../interfaces/ChequebookBalanceResponse.md)\>

***

### withdraw()

> **withdraw**(`amount`, `gasPrice?`, `requestOptions?`): `Promise`\<[`TransactionId`](../classes/TransactionId.md)\>

Defined in: [bee-js/src/modules/chequebook.ts:66](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/chequebook.ts#L66)

Withdraws tokens from the chequebook to the node wallet.

#### Parameters

##### amount

Amount of BZZ tokens to withdraw. If not providing a `BZZ` instance, the amount is denoted in PLUR.

`string` | `bigint` | [`NumberString`](../type-aliases/NumberString.md) | [`BZZ`](../classes/BZZ.md)

##### gasPrice?

Gas Price in WEI for the transaction call.

`string` | `bigint` | [`NumberString`](../type-aliases/NumberString.md)

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`TransactionId`](../classes/TransactionId.md)\>
