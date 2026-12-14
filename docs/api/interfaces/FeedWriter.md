# Interface: FeedWriter

Defined in: [bee-js/src/types/index.ts:544](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L544)

FeedWriter is an interface for updating feeds

## Extends

- [`FeedReader`](FeedReader.md)

## Properties

### owner

> `readonly` **owner**: [`EthAddress`](../classes/EthAddress.md)

Defined in: [bee-js/src/types/index.ts:522](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L522)

#### Inherited from

[`FeedReader`](FeedReader.md).[`owner`](FeedReader.md#owner)

***

### topic

> `readonly` **topic**: [`Topic`](../classes/Topic.md)

Defined in: [bee-js/src/types/index.ts:523](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L523)

#### Inherited from

[`FeedReader`](FeedReader.md).[`topic`](FeedReader.md#topic)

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

#### Inherited from

[`FeedReader`](FeedReader.md).[`download`](FeedReader.md#download)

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

#### Inherited from

[`FeedReader`](FeedReader.md).[`downloadPayload`](FeedReader.md#downloadpayload)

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

#### Inherited from

[`FeedReader`](FeedReader.md).[`downloadReference`](FeedReader.md#downloadreference)

***

### ~~upload()~~

> **upload**(`postageBatchId`, `reference`, `options?`): `Promise`\<[`UploadResult`](UploadResult.md)\<[`Reference`](../classes/Reference.md)\>\>

Defined in: [bee-js/src/types/index.ts:556](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L556)

Upload a new feed update

#### Parameters

##### postageBatchId

Postage BatchId to be used to upload the data with

`string` | [`BatchId`](../classes/BatchId.md)

##### reference

The reference to be stored in the new update

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`Reference`](../classes/Reference.md)

##### options?

[`FeedUploadOptions`](FeedUploadOptions.md)

Additional options like `at`

#### Returns

`Promise`\<[`UploadResult`](UploadResult.md)\<[`Reference`](../classes/Reference.md)\>\>

UpdateResult that points at Single Owner Chunk that contains the new update and pointer to the updated chunk reference.

#### Deprecated

Use `uploadReference` or `uploadPayload` instead to disambiguate how the data should be interpreted.

***

### uploadPayload()

> **uploadPayload**(`postageBatchId`, `payload`, `options?`): `Promise`\<[`UploadResult`](UploadResult.md)\<[`Reference`](../classes/Reference.md)\>\>

Defined in: [bee-js/src/types/index.ts:568](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L568)

#### Parameters

##### postageBatchId

`string` | [`BatchId`](../classes/BatchId.md)

##### payload

`string` | `Uint8Array`\<`ArrayBufferLike`\>

##### options?

[`FeedUploadOptions`](FeedUploadOptions.md)

#### Returns

`Promise`\<[`UploadResult`](UploadResult.md)\<[`Reference`](../classes/Reference.md)\>\>

***

### uploadReference()

> **uploadReference**(`postageBatchId`, `reference`, `options?`): `Promise`\<[`UploadResult`](UploadResult.md)\<[`Reference`](../classes/Reference.md)\>\>

Defined in: [bee-js/src/types/index.ts:562](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L562)

#### Parameters

##### postageBatchId

`string` | [`BatchId`](../classes/BatchId.md)

##### reference

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`Reference`](../classes/Reference.md)

##### options?

[`FeedUploadOptions`](FeedUploadOptions.md)

#### Returns

`Promise`\<[`UploadResult`](UploadResult.md)\<[`Reference`](../classes/Reference.md)\>\>
