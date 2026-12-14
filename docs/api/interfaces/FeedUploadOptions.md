# Interface: FeedUploadOptions

Defined in: [bee-js/src/feed/index.ts:47](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/feed/index.ts#L47)

## Extends

- [`UploadOptions`](UploadOptions.md).`Omit`\<[`FeedUpdateOptions`](FeedUpdateOptions.md), `"after"`\>

## Properties

### act?

> `optional` **act**: `boolean`

Defined in: [bee-js/src/types/index.ts:136](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L136)

If set to true, an ACT will be created for the uploaded data.

#### Inherited from

[`UploadOptions`](UploadOptions.md).[`act`](UploadOptions.md#act)

***

### actHistoryAddress?

> `optional` **actHistoryAddress**: `string` \| `Uint8Array`\<`ArrayBufferLike`\> \| [`Reference`](../classes/Reference.md)

Defined in: [bee-js/src/types/index.ts:138](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L138)

#### Inherited from

[`UploadOptions`](UploadOptions.md).[`actHistoryAddress`](UploadOptions.md#acthistoryaddress)

***

### at?

> `optional` **at**: `number`

Defined in: [bee-js/src/feed/index.ts:51](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/feed/index.ts#L51)

Unix timestamp (seconds) stored in the feed update. Defaults to the current time.

#### Overrides

[`FeedUpdateOptions`](FeedUpdateOptions.md).[`at`](FeedUpdateOptions.md#at)

***

### deferred?

> `optional` **deferred**: `boolean`

Defined in: [bee-js/src/types/index.ts:178](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L178)

Determines if the uploaded data should be sent to the network immediately (eq. deferred=false) or in a deferred fashion (eq. deferred=true).

With deferred style client uploads all the data to Bee node first and only then Bee node starts push the data to network itself. The progress of this upload can be tracked with tags.
With non-deferred style client uploads the data to Bee which immediately starts pushing the data to network. The request is only finished once all the data was pushed through the Bee node to the network.

In future there will be move to the non-deferred style and even the support for deferred upload will be removed from Bee itself.

#### Default

```ts
true
```

#### Inherited from

[`UploadOptions`](UploadOptions.md).[`deferred`](UploadOptions.md#deferred)

***

### encrypt?

> `optional` **encrypt**: `boolean`

Defined in: [bee-js/src/types/index.ts:157](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L157)

Will encrypt the uploaded data and return longer hash which also includes the decryption key.

#### See

 - [Bee docs - Store with Encryption](https://docs.ethswarm.org/docs/develop/access-the-swarm/store-with-encryption)
 - [Bee API reference - `POST /bzz`](https://docs.ethswarm.org/api/#tag/BZZ/paths/~1bzz/post)
 - Reference

#### Inherited from

[`UploadOptions`](UploadOptions.md).[`encrypt`](UploadOptions.md#encrypt)

***

### hasTimestamp?

> `optional` **hasTimestamp**: `boolean`

Defined in: [bee-js/src/api/feed.ts:46](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/api/feed.ts#L46)

Whether the first 8 bytes of the payload are a timestamp

#### Inherited from

[`FeedUpdateOptions`](FeedUpdateOptions.md).[`hasTimestamp`](FeedUpdateOptions.md#hastimestamp)

***

### index?

> `optional` **index**: `number` \| [`FeedIndex`](../classes/FeedIndex.md)

Defined in: [bee-js/src/api/feed.ts:30](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/api/feed.ts#L30)

Fetch specific previous Feed's update (default fetches latest update)

#### Inherited from

[`FeedUpdateOptions`](FeedUpdateOptions.md).[`index`](FeedUpdateOptions.md#index)

***

### pin?

> `optional` **pin**: `boolean`

Defined in: [bee-js/src/types/index.ts:148](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L148)

Will pin the data locally in the Bee node as well.

Locally pinned data is possible to reupload to network if it disappear.

#### See

 - [Bee docs - Pinning](https://docs.ethswarm.org/docs/develop/access-the-swarm/pinning)
 - [Bee API reference - `POST /bzz`](https://docs.ethswarm.org/api/#tag/BZZ/paths/~1bzz/post)

#### Inherited from

[`UploadOptions`](UploadOptions.md).[`pin`](UploadOptions.md#pin)

***

### tag?

> `optional` **tag**: `number`

Defined in: [bee-js/src/types/index.ts:166](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/types/index.ts#L166)

Tags keep track of syncing the data with network. This option allows attach existing Tag UUID to the uploaded data.

#### See

 - [Bee API reference - `POST /bzz`](https://docs.ethswarm.org/api/#tag/BZZ/paths/~1bzz/post)
 - [Bee docs - Syncing / Tags](https://docs.ethswarm.org/docs/develop/access-the-swarm/syncing)

#### Link

Tag

#### Inherited from

[`UploadOptions`](UploadOptions.md).[`tag`](UploadOptions.md#tag)
