# Class: MantarayNode

Defined in: [bee-js/src/manifest/manifest.ts:85](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L85)

bee-js's Bee-client-coupled view of a Mantaray node: the trie structure,
marshaling, and byte-level operations all delegate to core-sdk's
`MantarayNode`; this class only adds what needs a live `Bee` instance
(uploading/downloading, ACT history, feed resolution).

## Constructors

### Constructor

> **new MantarayNode**(`core`): `MantarayNode`

Defined in: [bee-js/src/manifest/manifest.ts:88](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L88)

#### Parameters

##### core

`MantarayNode` = `...`

#### Returns

`MantarayNode`

## Properties

### core

> `readonly` **core**: `MantarayNode`

Defined in: [bee-js/src/manifest/manifest.ts:86](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L86)

## Accessors

### forks

#### Get Signature

> **get** **forks**(): `Map`\<`number`, \{ `node`: `MantarayNode`; `prefix`: `Uint8Array`; \}\>

Defined in: [bee-js/src/manifest/manifest.ts:112](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L112)

##### Returns

`Map`\<`number`, \{ `node`: `MantarayNode`; `prefix`: `Uint8Array`; \}\>

***

### fullPath

#### Get Signature

> **get** **fullPath**(): `Uint8Array`

Defined in: [bee-js/src/manifest/manifest.ts:124](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L124)

##### Returns

`Uint8Array`

***

### fullPathString

#### Get Signature

> **get** **fullPathString**(): `string`

Defined in: [bee-js/src/manifest/manifest.ts:128](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L128)

##### Returns

`string`

***

### metadata

#### Get Signature

> **get** **metadata**(): `Record`\<`string`, `string`\> \| `null` \| `undefined`

Defined in: [bee-js/src/manifest/manifest.ts:104](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L104)

##### Returns

`Record`\<`string`, `string`\> \| `null` \| `undefined`

***

### obfuscationKey

#### Get Signature

> **get** **obfuscationKey**(): `Uint8Array`

Defined in: [bee-js/src/manifest/manifest.ts:92](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L92)

##### Returns

`Uint8Array`

***

### parent

#### Get Signature

> **get** **parent**(): `MantarayNode` \| `null`

Defined in: [bee-js/src/manifest/manifest.ts:116](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L116)

##### Returns

`MantarayNode` \| `null`

***

### path

#### Get Signature

> **get** **path**(): `Uint8Array`

Defined in: [bee-js/src/manifest/manifest.ts:108](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L108)

##### Returns

`Uint8Array`

***

### selfAddress

#### Get Signature

> **get** **selfAddress**(): `Uint8Array`\<`ArrayBufferLike`\> \| `null`

Defined in: [bee-js/src/manifest/manifest.ts:96](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L96)

##### Returns

`Uint8Array`\<`ArrayBufferLike`\> \| `null`

***

### targetAddress

#### Get Signature

> **get** **targetAddress**(): `Uint8Array`

Defined in: [bee-js/src/manifest/manifest.ts:100](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L100)

##### Returns

`Uint8Array`

***

### type

#### Get Signature

> **get** **type**(): `number` \| `null`

Defined in: [bee-js/src/manifest/manifest.ts:120](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L120)

##### Returns

`number` \| `null`

## Methods

### addFork()

> **addFork**(`path`, `reference`, `metadata?`): `void`

Defined in: [bee-js/src/manifest/manifest.ts:220](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L220)

Adds a fork to the node.

#### Parameters

##### path

`string` | `Uint8Array`\<`ArrayBufferLike`\>

##### reference

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`Bytes`](Bytes.md) | [`Reference`](Reference.md)

##### metadata?

`Record`\<`string`, `string`\> | `null`

#### Returns

`void`

***

### calculateSelfAddress()

> **calculateSelfAddress**(): `Promise`\<[`Reference`](Reference.md)\>

Defined in: [bee-js/src/manifest/manifest.ts:238](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L238)

Calculates the self address of the node.

#### Returns

`Promise`\<[`Reference`](Reference.md)\>

***

### collect()

> **collect**(`nodes`): `MantarayNode`[]

Defined in: [bee-js/src/manifest/manifest.ts:298](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L298)

Returns an array of all nodes in the tree which have a target address set.

Must be called after `loadRecursively`.

#### Parameters

##### nodes

`MantarayNode`[] = `[]`

#### Returns

`MantarayNode`[]

***

### collectAndMap()

> **collectAndMap**(): `Record`\<`string`, `string`\>

Defined in: [bee-js/src/manifest/manifest.ts:307](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L307)

Returns a path:reference map of all nodes in the tree which have a target address set.

Must be called after `loadRecursively`.

#### Returns

`Record`\<`string`, `string`\>

***

### determineType()

> **determineType**(): `number`

Defined in: [bee-js/src/manifest/manifest.ts:311](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L311)

#### Returns

`number`

***

### find()

> **find**(`path`): `MantarayNode` \| `null`

Defined in: [bee-js/src/manifest/manifest.ts:282](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L282)

Finds a node in the tree by its path.

#### Parameters

##### path

`string` | `Uint8Array`\<`ArrayBufferLike`\>

#### Returns

`MantarayNode` \| `null`

***

### findClosest()

> **findClosest**(`path`, `current?`): \[`MantarayNode`, `Uint8Array`\<`ArrayBufferLike`\>\]

Defined in: [bee-js/src/manifest/manifest.ts:289](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L289)

Finds the closest node in the tree to the given path.

#### Parameters

##### path

`string` | `Uint8Array`\<`ArrayBufferLike`\>

##### current?

`Uint8Array`\<`ArrayBufferLike`\>

#### Returns

\[`MantarayNode`, `Uint8Array`\<`ArrayBufferLike`\>\]

***

### getDocsMetadata()

> **getDocsMetadata**(): `object`

Defined in: [bee-js/src/manifest/manifest.ts:148](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L148)

Returns the `swarm-index-document` and `swarm-error-document` metadata values.

#### Returns

`object`

##### errorDocument

> **errorDocument**: `string` \| `null`

##### indexDocument

> **indexDocument**: `string` \| `null`

***

### getRootMetadata()

> **getRootMetadata**(): [`Optional`](Optional.md)\<`Record`\<`string`, `string`\>\>

Defined in: [bee-js/src/manifest/manifest.ts:135](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L135)

Returns the metadata at the `/` path to access idiomatic properties.

#### Returns

[`Optional`](Optional.md)\<`Record`\<`string`, `string`\>\>

***

### loadRecursively()

> **loadRecursively**(`bee`, `options?`, `requestOptions?`): `Promise`\<`void`\>

Defined in: [bee-js/src/manifest/manifest.ts:275](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L275)

Loads the node and its children recursively.

#### Parameters

##### bee

[`Bee`](Bee.md)

##### options?

[`DownloadOptions`](../interfaces/DownloadOptions.md)

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

#### Returns

`Promise`\<`void`\>

***

### marshal()

> **marshal**(): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [bee-js/src/manifest/manifest.ts:187](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L187)

Gets the binary representation of the node.

#### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

***

### removeFork()

> **removeFork**(`path`): `void`

Defined in: [bee-js/src/manifest/manifest.ts:231](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L231)

Removes a fork from the node.

#### Parameters

##### path

`string` | `Uint8Array`\<`ArrayBufferLike`\>

#### Returns

`void`

***

### resolveFeed()

> **resolveFeed**(`bee`, `requestOptions?`): `Promise`\<[`Optional`](Optional.md)\<[`FeedPayloadResult`](../interfaces/FeedPayloadResult.md)\>\>

Defined in: [bee-js/src/manifest/manifest.ts:167](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L167)

Attempts to resolve the manifest as a feed, returning the latest update.

#### Parameters

##### bee

[`Bee`](Bee.md)

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

#### Returns

`Promise`\<[`Optional`](Optional.md)\<[`FeedPayloadResult`](../interfaces/FeedPayloadResult.md)\>\>

***

### saveRecursively()

#### Call Signature

> **saveRecursively**(`bee`, `postageBatchId`, `options`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](ActReference.md)\>\>

Defined in: [bee-js/src/manifest/manifest.ts:245](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L245)

Saves the node and its children recursively.

##### Parameters

###### bee

[`Bee`](Bee.md)

###### postageBatchId

`string` | [`BatchId`](BatchId.md)

###### options

[`UploadOptions`](../interfaces/UploadOptions.md) & `object`

###### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

##### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](ActReference.md)\>\>

#### Call Signature

> **saveRecursively**(`bee`, `postageBatchId`, `options?`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`Reference`](Reference.md)\>\>

Defined in: [bee-js/src/manifest/manifest.ts:251](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L251)

Saves the node and its children recursively.

##### Parameters

###### bee

[`Bee`](Bee.md)

###### postageBatchId

`string` | [`BatchId`](BatchId.md)

###### options?

[`UploadOptions`](../interfaces/UploadOptions.md) & `object`

###### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

##### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`Reference`](Reference.md)\>\>

#### Call Signature

> **saveRecursively**(`bee`, `postageBatchId`, `options?`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](ActReference.md) \| [`Reference`](Reference.md)\>\>

Defined in: [bee-js/src/manifest/manifest.ts:257](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L257)

Saves the node and its children recursively.

##### Parameters

###### bee

[`Bee`](Bee.md)

###### postageBatchId

`string` | [`BatchId`](BatchId.md)

###### options?

[`UploadOptions`](../interfaces/UploadOptions.md)

###### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

##### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](ActReference.md) \| [`Reference`](Reference.md)\>\>

***

### unmarshal()

> `static` **unmarshal**(`bee`, `reference`, `options?`, `requestOptions?`): `Promise`\<`MantarayNode`\>

Defined in: [bee-js/src/manifest/manifest.ts:196](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L196)

Downloads and unmarshals a MantarayNode from the given reference.

Do not forget calling `loadRecursively` on the returned node to load the entire tree.

#### Parameters

##### bee

[`Bee`](Bee.md)

##### reference

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`ActReference`](ActReference.md) | [`Reference`](Reference.md)

##### options?

[`DownloadOptions`](../interfaces/DownloadOptions.md)

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

#### Returns

`Promise`\<`MantarayNode`\>

***

### unmarshalFromData()

> `static` **unmarshalFromData**(`data`, `selfAddress`): `MantarayNode`

Defined in: [bee-js/src/manifest/manifest.ts:213](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/manifest/manifest.ts#L213)

Unmarshals a MantarayNode from the given data.

Do not forget calling `loadRecursively` on the returned node to load the entire tree.

#### Parameters

##### data

`Uint8Array`

##### selfAddress

`Uint8Array`

#### Returns

`MantarayNode`
