# Interface: FeedReader

Defined in: [bee-js/src/types/index.ts:521](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L521)

FeedReader is an interface for downloading feed updates

## Extended by

- [`FeedWriter`](FeedWriter.md)

## Properties

### owner

> `readonly` **owner**: [`EthAddress`](../classes/EthAddress.md)

Defined in: [bee-js/src/types/index.ts:522](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L522)

***

### topic

> `readonly` **topic**: [`Topic`](../classes/Topic.md)

Defined in: [bee-js/src/types/index.ts:523](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L523)

## Methods

### ~~download()~~

> **download**(`options?`): `Promise`\<[`FeedPayloadResult`](FeedPayloadResult.md)\>

Defined in: [bee-js/src/types/index.ts:528](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L528)

#### Parameters

##### options?

[`FeedUpdateOptions`](FeedUpdateOptions.md)

#### Returns

`Promise`\<[`FeedPayloadResult`](FeedPayloadResult.md)\>

#### Deprecated

Use `downloadReference` or `downloadPayload` instead to disambiguate how the data should be interpreted.

***

### downloadPayload()

> **downloadPayload**(`options?`): `Promise`\<[`FeedPayloadResult`](FeedPayloadResult.md)\>

Defined in: [bee-js/src/types/index.ts:538](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L538)

Downloads the feed update (latest if no index is specified) and returns it as a payload.

#### Parameters

##### options?

[`FeedUpdateOptions`](FeedUpdateOptions.md)

#### Returns

`Promise`\<[`FeedPayloadResult`](FeedPayloadResult.md)\>

***

### downloadReference()

> **downloadReference**(`options?`): `Promise`\<[`FeedReferenceResult`](FeedReferenceResult.md)\>

Defined in: [bee-js/src/types/index.ts:533](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L533)

Downloads the feed update (latest if no index is specified) and returns it as a reference.

#### Parameters

##### options?

[`FeedUpdateOptions`](FeedUpdateOptions.md)

#### Returns

`Promise`\<[`FeedReferenceResult`](FeedReferenceResult.md)\>
