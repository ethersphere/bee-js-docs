# Class: Messaging

Defined in: [bee-js/src/modules/messaging.ts:55](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/messaging.ts#L55)

Messaging protocols — PSS (Postal Service for Swarm) and GSOC. Method names keep
their `pss`/`gsoc` prefixes to distinguish the two protocols within the namespace.

Accessed as `bee.messaging`.

## Constructors

### Constructor

> **new Messaging**(`context`): `Messaging`

Defined in: [bee-js/src/modules/messaging.ts:56](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/messaging.ts#L56)

#### Parameters

##### context

`BeeContext`

#### Returns

`Messaging`

## Methods

### bpsPublish()

> **bpsPublish**(`principal`, `topic`, `options`, `handler?`): `Promise`\<[`BpsPublisher`](../interfaces/BpsPublisher.md)\>

Defined in: [bee-js/src/modules/messaging.ts:316](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/messaging.ts#L316)

Opens a BPS publisher stream as the signer (the principal or a rostered seat); resolves once authenticated.

#### Parameters

##### principal

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`EthAddress`](../classes/EthAddress.md)

##### topic

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`Topic`](../classes/Topic.md)

##### options

[`BpsPublishOptions`](../interfaces/BpsPublishOptions.md)

##### handler?

[`BpsMessageHandler`](../interfaces/BpsMessageHandler.md)\<[`BpsPublisher`](../interfaces/BpsPublisher.md)\>

#### Returns

`Promise`\<[`BpsPublisher`](../interfaces/BpsPublisher.md)\>

***

### bpsSubscribe()

> **bpsSubscribe**(`principal`, `topic`, `handler`, `options`): [`BpsSubscription`](../interfaces/BpsSubscription.md)

Defined in: [bee-js/src/modules/messaging.ts:278](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/messaging.ts#L278)

Subscribes to a BPS live channel; pass a previous subscription's `position` to resume without duplicates.

#### Parameters

##### principal

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`EthAddress`](../classes/EthAddress.md)

##### topic

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`Topic`](../classes/Topic.md)

##### handler

[`BpsMessageHandler`](../interfaces/BpsMessageHandler.md)

##### options

[`BpsSubscribeOptions`](../interfaces/BpsSubscribeOptions.md)

#### Returns

[`BpsSubscription`](../interfaces/BpsSubscription.md)

***

### gsocMine()

> **gsocMine**(`targetOverlay`, `identifier`, `proximity`): [`PrivateKey`](../classes/PrivateKey.md)

Defined in: [bee-js/src/modules/messaging.ts:168](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/messaging.ts#L168)

Mines the signer (a private key) to be used to send GSOC messages to the specific target overlay address.

#### Parameters

##### targetOverlay

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`PeerAddress`](../classes/PeerAddress.md)

##### identifier

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`Identifier`](../classes/Identifier.md)

##### proximity

`number` = `12`

#### Returns

[`PrivateKey`](../classes/PrivateKey.md)

***

### gsocSend()

> **gsocSend**(`postageBatchId`, `signer`, `identifier`, `data`, `options?`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`Reference`](../classes/Reference.md)\>\>

Defined in: [bee-js/src/modules/messaging.ts:203](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/messaging.ts#L203)

Sends a GSOC message with the specified signer and identifier.

**Warning! Only full nodes can accept GSOC messages.**

#### Parameters

##### postageBatchId

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md)

##### signer

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`PrivateKey`](../classes/PrivateKey.md)

##### identifier

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`Identifier`](../classes/Identifier.md)

##### data

`string` | `Uint8Array`\<`ArrayBufferLike`\>

##### options?

[`ChunkUploadOptions`](../interfaces/ChunkUploadOptions.md)

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`Reference`](../classes/Reference.md)\>\>

***

### gsocSubscribe()

> **gsocSubscribe**(`address`, `identifier`, `handler`, `options?`): [`GsocSubscription`](../interfaces/GsocSubscription.md)

Defined in: [bee-js/src/modules/messaging.ts:231](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/messaging.ts#L231)

Subscribes to GSOC messages for the specified owner (of the signer) and identifier.

**Warning! Only full nodes can accept GSOC messages.**

#### Parameters

##### address

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`EthAddress`](../classes/EthAddress.md)

##### identifier

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`Identifier`](../classes/Identifier.md)

##### handler

[`GsocMessageHandler`](../interfaces/GsocMessageHandler.md)

##### options?

[`GsocSubscribeOptions`](../interfaces/GsocSubscribeOptions.md)

SOC fields to receive and whether to cache the wrapped chunk; requires Bee 2.8.3 or later

#### Returns

[`GsocSubscription`](../interfaces/GsocSubscription.md)

***

### pssReceive()

> **pssReceive**(`topic`, `timeoutMsec`): `Promise`\<[`Bytes`](../classes/Bytes.md)\>

Defined in: [bee-js/src/modules/messaging.ts:128](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/messaging.ts#L128)

Receives a single message using the Postal Service for Swarm.

**Warning! Only full nodes can accept PSS messages.**

#### Parameters

##### topic

[`Topic`](../classes/Topic.md)

Topic name

##### timeoutMsec

`number` = `0`

Timeout in milliseconds

#### Returns

`Promise`\<[`Bytes`](../classes/Bytes.md)\>

***

### pssSend()

> **pssSend**(`postageBatchId`, `topic`, `target`, `data`, `recipient?`, `requestOptions?`): `Promise`\<`void`\>

Defined in: [bee-js/src/modules/messaging.ts:70](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/messaging.ts#L70)

Sends data to a recipient or target with the Postal Service for Swarm.

**Warning! Only full nodes can accept PSS messages.**

#### Parameters

##### postageBatchId

Postage BatchId that will be assigned to the sent message.

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md)

##### topic

[`Topic`](../classes/Topic.md)

Topic name

##### target

`string`

Target message address prefix

##### data

Message to send

`string` | `Uint8Array`\<`ArrayBufferLike`\>

##### recipient?

Optional recipient public key

`string` | [`PublicKey`](../classes/PublicKey.md)

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<`void`\>

***

### pssSubscribe()

> **pssSubscribe**(`topic`, `handler`): [`PssSubscription`](../interfaces/PssSubscription.md)

Defined in: [bee-js/src/modules/messaging.ts:94](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/messaging.ts#L94)

Subscribes to messages for the given topic with the Postal Service for Swarm.

**Warning! Only full nodes can accept PSS messages.**

#### Parameters

##### topic

[`Topic`](../classes/Topic.md)

Topic name

##### handler

[`PssMessageHandler`](../interfaces/PssMessageHandler.md)

Message handler interface

#### Returns

[`PssSubscription`](../interfaces/PssSubscription.md)
