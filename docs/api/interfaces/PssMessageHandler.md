# Interface: PssMessageHandler

Defined in: [bee-js/src/types/index.ts:390](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L390)

## Properties

### onClose()

> **onClose**: (`subscription`) => `void`

Defined in: [bee-js/src/types/index.ts:393](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L393)

#### Parameters

##### subscription

[`PssSubscription`](PssSubscription.md)

#### Returns

`void`

***

### onError()

> **onError**: (`error`, `subscription`) => `void`

Defined in: [bee-js/src/types/index.ts:392](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L392)

#### Parameters

##### error

[`BeeError`](../classes/BeeError.md)

##### subscription

[`PssSubscription`](PssSubscription.md)

#### Returns

`void`

***

### onMessage()

> **onMessage**: (`message`, `subscription`) => `void`

Defined in: [bee-js/src/types/index.ts:391](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L391)

#### Parameters

##### message

[`Bytes`](../classes/Bytes.md)

##### subscription

[`PssSubscription`](PssSubscription.md)

#### Returns

`void`
