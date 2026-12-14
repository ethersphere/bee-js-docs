# Class: RollingFeedReader

Defined in: [bee-js/src/modules/rolling-feed.ts:211](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/rolling-feed.ts#L211)

## Constructors

### Constructor

> **new RollingFeedReader**(`context`, `baseTopic`, `owner`, `periodLength`): `RollingFeedReader`

Defined in: [bee-js/src/modules/rolling-feed.ts:212](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/rolling-feed.ts#L212)

#### Parameters

##### context

`BeeContext`

##### baseTopic

[`Topic`](../classes/Topic.md)

##### owner

[`EthAddress`](../classes/EthAddress.md)

##### periodLength

`number`

#### Returns

`RollingFeedReader`

## Methods

### downloadPayload()

> **downloadPayload**(`options?`): `Promise`\<[`FeedPayloadResult`](../interfaces/FeedPayloadResult.md)\>

Defined in: [bee-js/src/modules/rolling-feed.ts:223](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/rolling-feed.ts#L223)

Reads the current period's feed; falls back to the previous period once if empty,
to tolerate clock skew between writer and reader.

#### Parameters

##### options?

`Omit`\<[`FeedUpdateOptions`](../interfaces/FeedUpdateOptions.md), `"index"`\>

#### Returns

`Promise`\<[`FeedPayloadResult`](../interfaces/FeedPayloadResult.md)\>

***

### downloadReference()

> **downloadReference**(): `Promise`\<[`FeedReferenceResult`](../interfaces/FeedReferenceResult.md)\>

Defined in: [bee-js/src/modules/rolling-feed.ts:241](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/rolling-feed.ts#L241)

Same as `downloadPayload`, but for a reference to data uploaded elsewhere.

#### Returns

`Promise`\<[`FeedReferenceResult`](../interfaces/FeedReferenceResult.md)\>
