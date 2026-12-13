# Interface: GsocMessageHandler

Defined in: [bee-js/src/types/index.ts:401](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/types/index.ts#L401)

## Properties

### onClose()

> **onClose**: (`subscription`) => `void`

Defined in: [bee-js/src/types/index.ts:404](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/types/index.ts#L404)

#### Parameters

##### subscription

[`GsocSubscription`](GsocSubscription.md)

#### Returns

`void`

***

### onError()

> **onError**: (`error`, `subscription`) => `void`

Defined in: [bee-js/src/types/index.ts:403](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/types/index.ts#L403)

#### Parameters

##### error

[`BeeError`](../classes/BeeError.md)

##### subscription

[`GsocSubscription`](GsocSubscription.md)

#### Returns

`void`

***

### onMessage()

> **onMessage**: (`message`, `subscription`) => `void`

Defined in: [bee-js/src/types/index.ts:402](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/types/index.ts#L402)

#### Parameters

##### message

[`Bytes`](../classes/Bytes.md)

##### subscription

[`GsocSubscription`](GsocSubscription.md)

#### Returns

`void`
