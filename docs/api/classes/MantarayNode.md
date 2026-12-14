# Class: MantarayNode

Defined in: [bee-js/src/manifest/manifest.ts:98](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L98)

bee-js's Bee-client-coupled view of a Mantaray node: the trie structure,
marshaling, and byte-level operations all delegate to core-sdk's
`MantarayNode`; this class only adds what needs a live `Bee` instance
(uploading/downloading, ACT history, feed resolution).

## Constructors

### Constructor

> **new MantarayNode**(`core`): `MantarayNode`

Defined in: [bee-js/src/manifest/manifest.ts:101](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L101)

#### Parameters

##### core

`MantarayNode` = `...`

#### Returns

`MantarayNode`

## Properties

### core

> `readonly` **core**: `MantarayNode`

Defined in: [bee-js/src/manifest/manifest.ts:99](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L99)

## Accessors

### forks

#### Get Signature

> **get** **forks**(): `Map`\<`number`, \{ `node`: `MantarayNode`; `prefix`: `Uint8Array`; \}\>

Defined in: [bee-js/src/manifest/manifest.ts:125](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L125)

##### Returns

`Map`\<`number`, \{ `node`: `MantarayNode`; `prefix`: `Uint8Array`; \}\>

***

### fullPath

#### Get Signature

> **get** **fullPath**(): `Uint8Array`

Defined in: [bee-js/src/manifest/manifest.ts:137](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L137)

##### Returns

`Uint8Array`

***

### fullPathString

#### Get Signature

> **get** **fullPathString**(): `string`

Defined in: [bee-js/src/manifest/manifest.ts:141](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L141)

##### Returns

`string`

***

### metadata

#### Get Signature

> **get** **metadata**(): `Record`\<`string`, `string`\> \| `null` \| `undefined`

Defined in: [bee-js/src/manifest/manifest.ts:117](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L117)

##### Returns

`Record`\<`string`, `string`\> \| `null` \| `undefined`

***

### obfuscationKey

#### Get Signature

> **get** **obfuscationKey**(): `Uint8Array`

Defined in: [bee-js/src/manifest/manifest.ts:105](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L105)

##### Returns

`Uint8Array`

***

### parent

#### Get Signature

> **get** **parent**(): `MantarayNode` \| `null`

Defined in: [bee-js/src/manifest/manifest.ts:129](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L129)

##### Returns

`MantarayNode` \| `null`

***

### path

#### Get Signature

> **get** **path**(): `Uint8Array`

Defined in: [bee-js/src/manifest/manifest.ts:121](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L121)

##### Returns

`Uint8Array`

***

### selfAddress

#### Get Signature

> **get** **selfAddress**(): `Uint8Array`\<`ArrayBufferLike`\> \| `null`

Defined in: [bee-js/src/manifest/manifest.ts:109](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L109)

##### Returns

`Uint8Array`\<`ArrayBufferLike`\> \| `null`

***

### targetAddress

#### Get Signature

> **get** **targetAddress**(): `Uint8Array`

Defined in: [bee-js/src/manifest/manifest.ts:113](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L113)

##### Returns

`Uint8Array`

***

### type

#### Get Signature

> **get** **type**(): `number` \| `null`

Defined in: [bee-js/src/manifest/manifest.ts:133](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L133)

##### Returns

`number` \| `null`

## Methods

### addFork()

> **addFork**(`path`, `reference`, `metadata?`): `void`

Defined in: [bee-js/src/manifest/manifest.ts:233](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L233)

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

Defined in: [bee-js/src/manifest/manifest.ts:251](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L251)

Calculates the self address of the node.

#### Returns

`Promise`\<[`Reference`](Reference.md)\>

***

### collect()

> **collect**(`nodes`): `MantarayNode`[]

Defined in: [bee-js/src/manifest/manifest.ts:311](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L311)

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

Defined in: [bee-js/src/manifest/manifest.ts:320](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L320)

Returns a path:reference map of all nodes in the tree which have a target address set.

Must be called after `loadRecursively`.

#### Returns

`Record`\<`string`, `string`\>

***

### determineType()

> **determineType**(): `number`

Defined in: [bee-js/src/manifest/manifest.ts:324](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L324)

#### Returns

`number`

***

### find()

> **find**(`path`): `MantarayNode` \| `null`

Defined in: [bee-js/src/manifest/manifest.ts:295](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L295)

Finds a node in the tree by its path.

#### Parameters

##### path

`string` | `Uint8Array`\<`ArrayBufferLike`\>

#### Returns

`MantarayNode` \| `null`

***

### findClosest()

> **findClosest**(`path`, `current?`): \[`MantarayNode`, `Uint8Array`\<`ArrayBufferLike`\>\]

Defined in: [bee-js/src/manifest/manifest.ts:302](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L302)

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

Defined in: [bee-js/src/manifest/manifest.ts:161](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L161)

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

Defined in: [bee-js/src/manifest/manifest.ts:148](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L148)

Returns the metadata at the `/` path to access idiomatic properties.

#### Returns

[`Optional`](Optional.md)\<`Record`\<`string`, `string`\>\>

***

### loadRecursively()

> **loadRecursively**(`bee`, `options?`, `requestOptions?`): `Promise`\<`void`\>

Defined in: [bee-js/src/manifest/manifest.ts:288](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L288)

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

Defined in: [bee-js/src/manifest/manifest.ts:200](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L200)

Gets the binary representation of the node.

#### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

***

### removeFork()

> **removeFork**(`path`): `void`

Defined in: [bee-js/src/manifest/manifest.ts:244](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L244)

Removes a fork from the node.

#### Parameters

##### path

`string` | `Uint8Array`\<`ArrayBufferLike`\>

#### Returns

`void`

***

### resolveFeed()

> **resolveFeed**(`bee`, `requestOptions?`): `Promise`\<[`Optional`](Optional.md)\<[`FeedPayloadResult`](../interfaces/FeedPayloadResult.md)\>\>

Defined in: [bee-js/src/manifest/manifest.ts:180](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L180)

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

Defined in: [bee-js/src/manifest/manifest.ts:258](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L258)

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

Defined in: [bee-js/src/manifest/manifest.ts:264](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L264)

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

Defined in: [bee-js/src/manifest/manifest.ts:270](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L270)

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

Defined in: [bee-js/src/manifest/manifest.ts:209](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L209)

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

Defined in: [bee-js/src/manifest/manifest.ts:226](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/manifest/manifest.ts#L226)

Unmarshals a MantarayNode from the given data.

Do not forget calling `loadRecursively` on the returned node to load the entire tree.

#### Parameters

##### data

`Uint8Array`

##### selfAddress

`Uint8Array`

#### Returns

`MantarayNode`
