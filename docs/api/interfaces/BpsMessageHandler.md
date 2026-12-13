---
title: 'Interface: BpsMessageHandler<S>'
---

# Interface: BpsMessageHandler\<S\>

Defined in: [bee-js/src/types/index.ts:465](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/types/index.ts#L465)

## Type Parameters

### S

`S` = [`BpsSubscription`](BpsSubscription.md)

## Properties

### onClose()

> **onClose**: (`subscription`, `event`) => `void`

Defined in: [bee-js/src/types/index.ts:469](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/types/index.ts#L469)

#### Parameters

##### subscription

`S`

##### event

[`BpsCloseEvent`](BpsCloseEvent.md)

#### Returns

`void`

***

### onError()

> **onError**: (`error`, `subscription`) => `void`

Defined in: [bee-js/src/types/index.ts:468](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/types/index.ts#L468)

#### Parameters

##### error

[`BeeError`](../classes/BeeError.md)

##### subscription

`S`

#### Returns

`void`

***

### onMessage()

> **onMessage**: (`message`, `subscription`) => `void`

Defined in: [bee-js/src/types/index.ts:466](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/types/index.ts#L466)

#### Parameters

##### message

[`BpsMessage`](BpsMessage.md)

##### subscription

`S`

#### Returns

`void`

***

### onRoster()?

> `optional` **onRoster**: (`roster`, `subscription`) => `void`

Defined in: [bee-js/src/types/index.ts:467](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/types/index.ts#L467)

#### Parameters

##### roster

[`EthAddress`](../classes/EthAddress.md)[]

##### subscription

`S`

#### Returns

`void`
