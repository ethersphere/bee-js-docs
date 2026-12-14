# Class: File

Defined in: [bee-js/src/modules/file.ts:24](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/file.ts#L24)

Single-file operations backed by the `/bzz` endpoint.

Accessed as `bee.file`.

## Constructors

### Constructor

> **new File**(`context`): `File`

Defined in: [bee-js/src/modules/file.ts:25](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/file.ts#L25)

#### Parameters

##### context

`BeeContext`

#### Returns

`File`

## Methods

### download()

> **download**(`resource`, `path`, `options?`, `requestOptions?`): `Promise`\<[`FileData`](../interfaces/FileData.md)\<[`Bytes`](../classes/Bytes.md)\>\>

Defined in: [bee-js/src/modules/file.ts:103](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/file.ts#L103)

Downloads a single file.

#### Parameters

##### resource

Swarm reference, Swarm CID, or ENS domain.

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`ActReference`](../classes/ActReference.md) | [`Reference`](../classes/Reference.md)

##### path

`string` = `''`

If reference points to manifest, then this parameter defines path to the file

##### options?

[`DownloadOptions`](../interfaces/DownloadOptions.md)

Options that affects the request behavior

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`FileData`](../interfaces/FileData.md)\<[`Bytes`](../classes/Bytes.md)\>\>

***

### downloadReadable()

> **downloadReadable**(`reference`, `path`, `options?`, `requestOptions?`): `Promise`\<[`FileData`](../interfaces/FileData.md)\<`ReadableStream`\<`Uint8Array`\<`ArrayBufferLike`\>\>\>\>

Defined in: [bee-js/src/modules/file.ts:148](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/file.ts#L148)

Downloads a single file as a readable stream.

#### Parameters

##### reference

Bee file reference in hex string (either 64 or 128 chars long), ENS domain or Swarm CID.

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`ActReference`](../classes/ActReference.md) | [`Reference`](../classes/Reference.md)

##### path

`string` = `''`

If reference points to manifest / collections, then this parameter defines path to the file

##### options?

[`DownloadOptions`](../interfaces/DownloadOptions.md)

Options that affects the request behavior

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`FileData`](../interfaces/FileData.md)\<`ReadableStream`\<`Uint8Array`\<`ArrayBufferLike`\>\>\>\>

***

### probe()

> **probe**(`resource`, `path`, `options?`, `requestOptions?`): `Promise`\<[`FileInformation`](../interfaces/FileInformation.md)\>

Defined in: [bee-js/src/modules/file.ts:122](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/file.ts#L122)

Fetches a file's size, type and name without downloading it, through `HEAD /bzz/{reference}/{path}`.

#### Parameters

##### resource

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`ActReference`](../classes/ActReference.md) | [`Reference`](../classes/Reference.md)

##### path

`string` = `''`

##### options?

[`DownloadOptions`](../interfaces/DownloadOptions.md)

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

#### Returns

`Promise`\<[`FileInformation`](../interfaces/FileInformation.md)\>

***

### upload()

#### Call Signature

> **upload**(`postageBatchId`, `data`, `name`, `options`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md)\>\>

Defined in: [bee-js/src/modules/file.ts:38](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/file.ts#L38)

Uploads a single file to a Bee node.

To download the file, use [download](#download).

##### Parameters

###### postageBatchId

Postage BatchId to be used to upload the data with

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md)

###### data

Data or file to be uploaded

`string` | `Uint8Array`\<`ArrayBufferLike`\> | `File` | `Readable`

###### name

Optional name of the uploaded file

`string` | `undefined`

###### options

[`FileUploadOptions`](../interfaces/FileUploadOptions.md) & `object`

Additional options like tag, encryption, pinning, content-type and request options

###### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

##### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md)\>\>

#### Call Signature

> **upload**(`postageBatchId`, `data`, `name?`, `options?`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`Reference`](../classes/Reference.md)\>\>

Defined in: [bee-js/src/modules/file.ts:45](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/file.ts#L45)

Uploads a single file to a Bee node.

To download the file, use [download](#download).

##### Parameters

###### postageBatchId

Postage BatchId to be used to upload the data with

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md)

###### data

Data or file to be uploaded

`string` | `Uint8Array`\<`ArrayBufferLike`\> | `File` | `Readable`

###### name?

`string`

Optional name of the uploaded file

###### options?

[`FileUploadOptions`](../interfaces/FileUploadOptions.md) & `object`

Additional options like tag, encryption, pinning, content-type and request options

###### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

##### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`Reference`](../classes/Reference.md)\>\>

#### Call Signature

> **upload**(`postageBatchId`, `data`, `name?`, `options?`, `requestOptions?`): `Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md) \| [`Reference`](../classes/Reference.md)\>\>

Defined in: [bee-js/src/modules/file.ts:52](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/file.ts#L52)

Uploads a single file to a Bee node.

To download the file, use [download](#download).

##### Parameters

###### postageBatchId

Postage BatchId to be used to upload the data with

`string` | `Uint8Array`\<`ArrayBufferLike`\> | [`BatchId`](../classes/BatchId.md)

###### data

Data or file to be uploaded

`string` | `Uint8Array`\<`ArrayBufferLike`\> | `File` | `Readable`

###### name?

`string`

Optional name of the uploaded file

###### options?

[`FileUploadOptions`](../interfaces/FileUploadOptions.md)

Additional options like tag, encryption, pinning, content-type and request options

###### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

##### Returns

`Promise`\<[`UploadResult`](../interfaces/UploadResult.md)\<[`ActReference`](../classes/ActReference.md) \| [`Reference`](../classes/Reference.md)\>\>
