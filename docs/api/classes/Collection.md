# Class: Collection

Defined in: [bee-js/src/modules/collection.ts:22](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/collection.ts#L22)

Collection (multi-file) operations backed by the `/bzz` endpoint.

Accessed as `bee.collection`.

## Constructors

### Constructor

> **new Collection**(`context`): `Collection`

Defined in: [bee-js/src/modules/collection.ts:23](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/collection.ts#L23)

#### Parameters

##### context

`BeeContext`

#### Returns

`Collection`

## Methods

### hashDirectory()

> **hashDirectory**(`dir`): `Promise`\<[`Reference`](../classes/Reference.md)\>

Defined in: [bee-js/src/modules/collection.ts:266](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/collection.ts#L266)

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

Defined in: [bee-js/src/modules/collection.ts:167](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/collection.ts#L167)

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

Defined in: [bee-js/src/modules/collection.ts:174](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/collection.ts#L174)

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

Defined in: [bee-js/src/modules/collection.ts:181](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/collection.ts#L181)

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

Defined in: [bee-js/src/modules/collection.ts:219](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/collection.ts#L219)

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

Defined in: [bee-js/src/modules/collection.ts:226](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/collection.ts#L226)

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

Defined in: [bee-js/src/modules/collection.ts:233](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/collection.ts#L233)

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

Defined in: [bee-js/src/modules/collection.ts:33](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/collection.ts#L33)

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

Defined in: [bee-js/src/modules/collection.ts:39](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/collection.ts#L39)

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

Defined in: [bee-js/src/modules/collection.ts:45](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/collection.ts#L45)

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

Defined in: [bee-js/src/modules/collection.ts:120](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/collection.ts#L120)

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

Defined in: [bee-js/src/modules/collection.ts:126](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/collection.ts#L126)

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

Defined in: [bee-js/src/modules/collection.ts:132](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/collection.ts#L132)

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

Defined in: [bee-js/src/modules/collection.ts:75](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/collection.ts#L75)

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

Defined in: [bee-js/src/modules/collection.ts:81](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/collection.ts#L81)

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

Defined in: [bee-js/src/modules/collection.ts:87](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/modules/collection.ts#L87)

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
