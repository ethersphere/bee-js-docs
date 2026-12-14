# Class: Collection

Defined in: [bee-js/src/modules/collection.ts:21](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/collection.ts#L21)

Collection (multi-file) operations backed by the `/bzz` endpoint.

Accessed as `bee.collection`.

## Constructors

### Constructor

> **new Collection**(`context`): `Collection`

Defined in: [bee-js/src/modules/collection.ts:22](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/collection.ts#L22)

#### Parameters

##### context

`BeeContext`

#### Returns

`Collection`

## Methods

### hashDirectory()

> **hashDirectory**(`dir`): `Promise`\<[`Reference`](../classes/Reference.md)\>

Defined in: [bee-js/src/modules/collection.ts:265](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/collection.ts#L265)

Hashes a directory locally and returns the root hash (Swarm reference).

The actual Swarm reference may be different as there is no canonical hashing of directories.

#### Parameters

##### dir

`string`

#### Returns

`Promise`\<[`Reference`](../classes/Reference.md)\>

***

### stream()

#### Call Signature

> **stream**(`postageBatchId`, `files`, `onUploadProgress`, `options`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md)\>\>

Defined in: [bee-js/src/modules/collection.ts:166](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/collection.ts#L166)

Uploads a collection of files by streaming them to the Bee node, which supports arbitrary
sizes, but may be slower due to uploading chunks one by one.

Only intended for the browser environment.

##### Parameters

###### postageBatchId

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md)

###### files

`File`[] | `FileList`

###### onUploadProgress

(`progress`) => `void` | `undefined`

###### options

[`UploadOptions`](../interfaces/UploadOptions.md) & `object`

###### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

##### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md)\>\>

#### Call Signature

> **stream**(`postageBatchId`, `files`, `onUploadProgress?`, `options?`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`Reference`](../classes/Reference.md)\>\>

Defined in: [bee-js/src/modules/collection.ts:173](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/collection.ts#L173)

Uploads a collection of files by streaming them to the Bee node, which supports arbitrary
sizes, but may be slower due to uploading chunks one by one.

Only intended for the browser environment.

##### Parameters

###### postageBatchId

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md)

###### files

`File`[] | `FileList`

###### onUploadProgress?

(`progress`) => `void`

###### options?

[`UploadOptions`](../interfaces/UploadOptions.md) & `object`

###### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

##### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`Reference`](../classes/Reference.md)\>\>

#### Call Signature

> **stream**(`postageBatchId`, `files`, `onUploadProgress?`, `options?`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md) \| [`Reference`](../classes/Reference.md)\>\>

Defined in: [bee-js/src/modules/collection.ts:180](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/collection.ts#L180)

Uploads a collection of files by streaming them to the Bee node, which supports arbitrary
sizes, but may be slower due to uploading chunks one by one.

Only intended for the browser environment.

##### Parameters

###### postageBatchId

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md)

###### files

`File`[] | `FileList`

###### onUploadProgress?

(`progress`) => `void`

###### options?

[`UploadOptions`](../interfaces/UploadOptions.md)

###### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

##### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md) \| [`Reference`](../classes/Reference.md)\>\>

***

### streamFromDirectory()

#### Call Signature

> **streamFromDirectory**(`postageBatchId`, `dir`, `onUploadProgress`, `options`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md)\>\>

Defined in: [bee-js/src/modules/collection.ts:218](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/collection.ts#L218)

Uploads a directory by streaming its contents directly to the Bee node, which supports
arbitrary directory sizes, but may be slower due to uploading chunks one by one.

Only intended for the Node.js environment.

##### Parameters

###### postageBatchId

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md)

###### dir

`string`

###### onUploadProgress

(`progress`) => `void` | `undefined`

###### options

[`CollectionUploadOptions`](../interfaces/CollectionUploadOptions.md) & `object`

###### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

##### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md)\>\>

#### Call Signature

> **streamFromDirectory**(`postageBatchId`, `dir`, `onUploadProgress?`, `options?`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`Reference`](../classes/Reference.md)\>\>

Defined in: [bee-js/src/modules/collection.ts:225](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/collection.ts#L225)

Uploads a directory by streaming its contents directly to the Bee node, which supports
arbitrary directory sizes, but may be slower due to uploading chunks one by one.

Only intended for the Node.js environment.

##### Parameters

###### postageBatchId

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md)

###### dir

`string`

###### onUploadProgress?

(`progress`) => `void`

###### options?

[`CollectionUploadOptions`](../interfaces/CollectionUploadOptions.md) & `object`

###### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

##### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`Reference`](../classes/Reference.md)\>\>

#### Call Signature

> **streamFromDirectory**(`postageBatchId`, `dir`, `onUploadProgress?`, `options?`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md) \| [`Reference`](../classes/Reference.md)\>\>

Defined in: [bee-js/src/modules/collection.ts:232](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/collection.ts#L232)

Uploads a directory by streaming its contents directly to the Bee node, which supports
arbitrary directory sizes, but may be slower due to uploading chunks one by one.

Only intended for the Node.js environment.

##### Parameters

###### postageBatchId

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md)

###### dir

`string`

###### onUploadProgress?

(`progress`) => `void`

###### options?

[`CollectionUploadOptions`](../interfaces/CollectionUploadOptions.md)

###### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

##### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md) \| [`Reference`](../classes/Reference.md)\>\>

***

### upload()

#### Call Signature

> **upload**(`postageBatchId`, `collection`, `options`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md)\>\>

Defined in: [bee-js/src/modules/collection.ts:32](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/collection.ts#L32)

Uploads a collection that you assemble yourself.

##### Parameters

###### postageBatchId

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md)

###### collection

[`Collection`](../type-aliases/Collection.md)

###### options

[`CollectionUploadOptions`](../interfaces/CollectionUploadOptions.md) & `object`

Collection and request options

###### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

##### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md)\>\>

#### Call Signature

> **upload**(`postageBatchId`, `collection`, `options?`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`Reference`](../classes/Reference.md)\>\>

Defined in: [bee-js/src/modules/collection.ts:38](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/collection.ts#L38)

Uploads a collection that you assemble yourself.

##### Parameters

###### postageBatchId

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md)

###### collection

[`Collection`](../type-aliases/Collection.md)

###### options?

[`CollectionUploadOptions`](../interfaces/CollectionUploadOptions.md) & `object`

Collection and request options

###### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

##### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`Reference`](../classes/Reference.md)\>\>

#### Call Signature

> **upload**(`postageBatchId`, `collection`, `options?`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md) \| [`Reference`](../classes/Reference.md)\>\>

Defined in: [bee-js/src/modules/collection.ts:44](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/collection.ts#L44)

Uploads a collection that you assemble yourself.

##### Parameters

###### postageBatchId

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md)

###### collection

[`Collection`](../type-aliases/Collection.md)

###### options?

[`CollectionUploadOptions`](../interfaces/CollectionUploadOptions.md)

Collection and request options

###### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

##### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md) \| [`Reference`](../classes/Reference.md)\>\>

***

### uploadFromDirectory()

#### Call Signature

> **uploadFromDirectory**(`postageBatchId`, `dir`, `options`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md)\>\>

Defined in: [bee-js/src/modules/collection.ts:119](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/collection.ts#L119)

Uploads a collection of files from a directory on the filesystem.

Available only in Node.js as it uses the `fs` module.

##### Parameters

###### postageBatchId

Postage BatchId to be used to upload the data with

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md)

###### dir

`string`

the path of the files to be uploaded

###### options

[`CollectionUploadOptions`](../interfaces/CollectionUploadOptions.md) & `object`

Additional options like tag, encryption, pinning and request options

###### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

##### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md)\>\>

#### Call Signature

> **uploadFromDirectory**(`postageBatchId`, `dir`, `options?`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`Reference`](../classes/Reference.md)\>\>

Defined in: [bee-js/src/modules/collection.ts:125](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/collection.ts#L125)

Uploads a collection of files from a directory on the filesystem.

Available only in Node.js as it uses the `fs` module.

##### Parameters

###### postageBatchId

Postage BatchId to be used to upload the data with

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md)

###### dir

`string`

the path of the files to be uploaded

###### options?

[`CollectionUploadOptions`](../interfaces/CollectionUploadOptions.md) & `object`

Additional options like tag, encryption, pinning and request options

###### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

##### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`Reference`](../classes/Reference.md)\>\>

#### Call Signature

> **uploadFromDirectory**(`postageBatchId`, `dir`, `options?`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md) \| [`Reference`](../classes/Reference.md)\>\>

Defined in: [bee-js/src/modules/collection.ts:131](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/collection.ts#L131)

Uploads a collection of files from a directory on the filesystem.

Available only in Node.js as it uses the `fs` module.

##### Parameters

###### postageBatchId

Postage BatchId to be used to upload the data with

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md)

###### dir

`string`

the path of the files to be uploaded

###### options?

[`CollectionUploadOptions`](../interfaces/CollectionUploadOptions.md)

Additional options like tag, encryption, pinning and request options

###### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

##### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md) \| [`Reference`](../classes/Reference.md)\>\>

***

### uploadFromFileList()

#### Call Signature

> **uploadFromFileList**(`postageBatchId`, `fileList`, `options`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md)\>\>

Defined in: [bee-js/src/modules/collection.ts:74](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/collection.ts#L74)

Uploads a collection of files using the browser `FileList` API.

##### Parameters

###### postageBatchId

Postage BatchId to be used to upload the data with

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md)

###### fileList

list of files to be uploaded

`File`[] | `FileList`

###### options

[`CollectionUploadOptions`](../interfaces/CollectionUploadOptions.md) & `object`

Additional options like tag, encryption, pinning and request options

###### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

##### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md)\>\>

#### Call Signature

> **uploadFromFileList**(`postageBatchId`, `fileList`, `options?`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`Reference`](../classes/Reference.md)\>\>

Defined in: [bee-js/src/modules/collection.ts:80](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/collection.ts#L80)

Uploads a collection of files using the browser `FileList` API.

##### Parameters

###### postageBatchId

Postage BatchId to be used to upload the data with

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md)

###### fileList

list of files to be uploaded

`File`[] | `FileList`

###### options?

[`CollectionUploadOptions`](../interfaces/CollectionUploadOptions.md) & `object`

Additional options like tag, encryption, pinning and request options

###### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

##### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`Reference`](../classes/Reference.md)\>\>

#### Call Signature

> **uploadFromFileList**(`postageBatchId`, `fileList`, `options?`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md) \| [`Reference`](../classes/Reference.md)\>\>

Defined in: [bee-js/src/modules/collection.ts:86](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/collection.ts#L86)

Uploads a collection of files using the browser `FileList` API.

##### Parameters

###### postageBatchId

Postage BatchId to be used to upload the data with

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md)

###### fileList

list of files to be uploaded

`File`[] | `FileList`

###### options?

[`CollectionUploadOptions`](../interfaces/CollectionUploadOptions.md)

Additional options like tag, encryption, pinning and request options

###### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

##### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md) \| [`Reference`](../classes/Reference.md)\>\>
