---
title: Migrating from v13 to v14
id: migrating-to-v14
slug: /migrating-to-v14
sidebar_label: Migrating from v13
description: What changed in bee-js v14, which Bee version it needs, how to run the bundled codemod, and the changes you have to make by hand.
---

Version 14 targets Bee 2.8.4 and `@ethersphere/core-sdk` 2.1. Most of its breaking changes have one of two causes: Bee 2.8.4 returns 81-byte ACT references, and `core-sdk` 2.0 replaced the callback-based `ChunkSplitter` constructor with an options object. A codemod rewrites the common patterns for both.

## Requirements

- Bee 2.8.4 or later, which serves API version 9.3.0. `bee.status.isSupportedApiVersion()` compares major API versions, so bee-js 14 reports an older node as unsupported, and bee-js 13 reports a Bee 2.8.4 node as unsupported.
- Node.js 22 or later, when you run bee-js in Node.js. See [Node.js 22 and the built-in WebSocket](#nodejs-22-and-the-built-in-websocket).
- If your project depends on `@ethersphere/core-sdk` directly, upgrade it to 2.1 together with `bee-js`.

:::warning Upgrade bee-js before your nodes
bee-js 13 cannot parse the 81-byte ACT references that Bee 2.8.4 returns. Once a node is upgraded, `bee.grantee.create` and ACT uploads made through bee-js 13 fail with `Bytes#checkByteLength: bytes length is 81 but expected 32 or 64`. Ship the bee-js 14 upgrade no later than the node upgrade.
:::

## Run the codemod

The codemod that ships with the library also covers v14. Point it at your sources and name the version you are migrating from:

```sh
npx bee-js-codemod ./src --from v13
```

It has the same requirements as the [v13 codemod](./migrating-to-v13.md#run-the-codemod): TypeScript 5.x installed in your project, and a clean working tree, since files are edited in place. Running it again on migrated code changes nothing.

It rewrites the following:

- `new ChunkSplitter(ChunkSplitter.NOOP)`, including the `encrypted` flag, becomes the options constructor.
- An `onBatch` callback that uploads each chunk of the batch becomes an `onChunk` callback.
- `.hash()` on the result of `ChunkSplitter#finalize()` is dropped, because `finalize()` now returns a `Reference`.
- The chunk callback of the `core-sdk` `MantarayNode#saveRecursively`, also when reached through `node.core`, receives `{ address, data }`.
- `await bee.feed.createManifest(...)` becomes `(await bee.feed.createManifest(...)).reference`, and a returned promise gets `.then(({ reference }) => reference)`.

It leaves a `ChunkSplitter` alone when the conversion could change behavior: a callback that returns parity chunks, uses `ChunkBuilder` members without an `onChunk` equivalent, exits the loop early or passes the builder on; a named callback that is also used elsewhere; and a constructor with a custom `maxShards`. It does not recognize the erasure-coding setup described in [`core-sdk` 2.0](#core-sdk-20) either. Those cases need the manual changes below.

## What changed

### `feed.createManifest` returns an `UploadResult`

`bee.feed.createManifest` resolves to the same `UploadResult` that the other upload methods return, instead of a bare `Reference`:

```js
// v13
const manifest = await bee.feed.createManifest(batchId, topic, owner)

// v14
const { reference: manifest } = await bee.feed.createManifest(batchId, topic, owner)
```

The result also carries `tagUid`, `encryptionForced` and, for ACT, the `historyAddress` that a reader needs to resolve the manifest. In v13 a feed manifest created with `act: true` could only be read by passing the history address you had uploaded with.

### ACT references are 81 bytes

From Bee 2.8.4, every ACT upload returns a sealed reference: the encrypted 64-byte reference, a 16-byte random nonce and a version byte, 81 bytes in total (162 hex characters). bee-js 14 represents it with `ActReference`, a class from `core-sdk` that `bee-js` re-exports.

`ActReference` extends `Bytes`, not `Reference`, because it cannot be used everywhere a reference can. It has no `toCid` method, it does not fit into a manifest fork, and a feed update cannot point to it. It also accepts the legacy 32 and 64 byte ACT references that older Bee versions return.

The upload methods are overloaded on the `act` option, so the reference type follows the options you pass:

```ts
import { ActReference, Reference, UploadResult } from '@ethersphere/bee-js'

// UploadResult<Reference>
const plain = await bee.file.upload(batchId, data, 'notes.txt')

// UploadResult<ActReference>
const shared = await bee.file.upload(batchId, data, 'notes.txt', { act: true, actHistoryAddress })
```

When `act` is only known at runtime, the result is `UploadResult<Reference | ActReference>`. Narrow it with `instanceof`:

```ts
const options: FileUploadOptions = { act: shareWithGrantees }
const { reference } = await bee.file.upload(batchId, data, 'notes.txt', options)

if (reference instanceof ActReference) {
  // only readable with actPublisher and actHistoryAddress
}
```

Code that stores upload results in a variable typed `Reference` stops compiling where `act` can be enabled. Widen the type to `Reference | ActReference`, or handle the ACT case separately. The compiler error is worth reading before silencing it: it points at places where an ACT reference would have flowed into an API that cannot use it.

The other ACT changes:

- `UploadResult` is generic, `UploadResult<R extends Reference | ActReference = Reference>`. Without a type argument it is the same type as in v13.
- `UploadResult` has a new `encryptionForced` field. Bee encrypts every ACT upload and sets it to `true` when you did not ask for encryption yourself.
- `bee.grantee.create` and `bee.grantee.patch` return the grantee list reference `ref` as an `ActReference`. The history reference `historyref` stays a 32-byte `Reference`.
- The download methods (`bee.data.download`, `bee.file.download`, their readable and probe variants, and `MantarayNode.unmarshal`) accept an `ActReference` or its 162-character hex string.
- Uploading the same content twice with ACT returns two different references, because each upload draws a new nonce. Do not deduplicate or cache by ACT reference.
- Uploading a feed update with `act: true` throws `Feed updates cannot be uploaded with ACT`.
- `MantarayNode#saveRecursively` with `act: true` uploads only the root node with ACT and returns an `ActReference` for it. The nodes below the root are uploaded encrypted, because an 81-byte reference does not fit in a manifest node. v13 uploaded every node with ACT and stored a history address in the metadata of each fork. `loadRecursively` still reads manifests saved that way.
- An ACT download without `actTimestamp` reads the latest version of the grantee history.

Where you persist references, for example in a database column or a validation pattern, allow 162 hex characters next to 64 and 128.

### `core-sdk` 2.0

`bee-js` 14 depends on `core-sdk` 2.x, which changed how `ChunkSplitter` reports chunks. The constructor takes an options object, and `onChunk` is called once for every chunk it produces: data and intermediate chunks, and with redundancy also parity chunks and the replicas of the root chunk:

```js
// v13
const splitter = new ChunkSplitter(async batch => {
  for (const { chunk } of batch) {
    await upload(chunk.hash(), chunk.build())
  }
  return []
})
await splitter.append(data)
const root = (await splitter.finalize()).hash()

// v14
const splitter = new ChunkSplitter({
  onChunk: async ({ address, data }) => {
    await upload(address, data)
  },
})
await splitter.append(data)
const root = await splitter.finalize()
```

The options are `encrypted`, `redundancyLevel` and `onChunk`. When you only need the root reference, `ChunkSplitter.split(data, options)` does all three steps in one call.

Erasure coding is configured with `redundancyLevel` instead of being assembled from helpers. `makeErasureBatch` and `makeIntermediateChunkHandler` are no longer exported, and the codemod does not convert this pattern:

```js
// v13
const splitter = new ChunkSplitter(
  makeErasureBatch(level, false, async () => {}),
  getMaxShards(level, false),
  false,
  makeIntermediateChunkHandler(level),
)
await splitter.append(data)
const root = await splitter.finalize()

// v14
const root = await ChunkSplitter.split(data, { redundancyLevel: level })
```

The `core-sdk` `MantarayNode#saveRecursively` takes the same `onChunk` callback and an optional `{ redundancyLevel }`, applies that redundancy to every node it saves, and resolves to `{ reference }`. The `bee-js` `MantarayNode#saveRecursively`, which uploads through a Bee node, keeps its signature.

### `transaction.rebroadcast` is deprecated

`bee.transaction.rebroadcast` still works and returns the hash of the replacement transaction. Use `bee.transaction.resend` instead, which can raise the fees and reports every hash the transaction has had:

```js
const { transactionHash, nonce, previousTransactionHashes } = await bee.transaction.resend(pendingHash, {
  gasFeeBumpPercent: 25,
})
```

`gasFeeBumpPercent` must be an integer from 15 to 100. See [Transaction fees](./buying-storage.md#transaction-fees).

### `RedundancyLevel.OFF` is sent to Bee

Before v14, `redundancyLevel: RedundancyLevel.OFF` was dropped from the request because its value is `0`, and Bee applied its own default level, which is `MEDIUM` on Bee 2.8.4. bee-js 14 sends it, so these uploads now store no parity chunks and return different references than before. Uploads without a `redundancyLevel` are unchanged and still use Bee's default.

### Feed reads by timestamp are deprecated

Bee 2.8.4 no longer looks up feed updates by timestamp. It ignores the `at` query parameter and returns the latest update. The `at` option of feed reads is deprecated in bee-js 14. It only had an effect in `bee.rollingFeed` reads, because `FeedReader` methods never sent it. To read an earlier update, pass its `index` instead:

```js
const reader = bee.feed.makeReader(topic, owner)
const { reference } = await reader.downloadReference({ index: 0 })
```

The `at` option of feed writes is unchanged. It sets the timestamp stored in the update.

The new `after` option of feed reads is not a replacement for `at`. It sets the index where Bee starts searching for the latest update, and the result is always the latest update. See [Faster Lookups on Long Feeds](./soc-and-feeds.md#faster-lookups-on-long-feeds).

### Node.js 22 and the built-in WebSocket

bee-js 14 opens its WebSocket connections for PSS, GSOC, BPS and the chunk stream with the `WebSocket` class that Node.js 22 and browsers provide, and no longer depends on the `ws` package. On an older Node.js version, these methods throw `WebSocket is not available: bee-js requires Node.js 22 or newer`.

In Node.js, the headers you set on the `Bee` instance are still sent with the WebSocket handshake. Browsers do not allow headers on a WebSocket, so they are left out there, as in v13.

The messages that `onError` callbacks receive come from the built-in client and differ from the ones `ws` produced. When a connection cannot be opened and Node.js gives no details, the message is `WebSocket error`.

If you installed `@types/ws` only for the type declarations of bee-js 13, you can remove it.

### Smaller changes

- `Optional`, the type of `UploadResult.historyAddress` and a few other fields, is now a class of `bee-js` and exported from it. `bee-js` no longer depends on `cafe-utility`, so import `Optional` from `@ethersphere/bee-js` if you reference the type.
- The browser bundle `dist/index.browser.min.js` is built with esbuild as a plain script that defines the `BeeJs` global. Loading it with `<script>` works as before. Loading it through AMD or CommonJS does not.

## New in v14

- [Pub/Sub (BPS)](./bps.md): live publish and subscribe channels relayed by a broker node, through `bee.messaging.bpsPublish` and `bee.messaging.bpsSubscribe`.
- [Chunk stream](./chunk-stream.md): `bee.chunk.openStream` opens a WebSocket over which chunk downloads and uploads are pipelined. Requires Bee 2.8.4.
- [Connecting to a peer](./bps.md#connect-to-the-broker): `bee.connectivity.connect` connects the node to a peer by its underlay multiaddress, for example to reach a BPS broker.
- [Faster feed lookups](./soc-and-feeds.md#faster-lookups-on-long-feeds): the `after` option of feed reads starts Bee's search for the latest update at a known index.
- [Paging tags by UID](./tracking-uploads.md#listing-tags): `bee.tag.getAll({ after })` returns the tags after a given UID, so pages stay stable while uploads create new tags.
- [Probing files](./upload-download.md#probing-a-file): `bee.file.probe` returns the size, content type and name of a file without downloading it.
- [Fee priority](./buying-storage.md#transaction-fees): `feePriority` on stamp purchases and other transactions, and `bee.transaction.resend`.

## After migrating

- Run your type checker. The remaining errors are usually places where an upload result with a runtime `act` flag meets a `Reference` type.
- Search for `makeErasureBatch`, `makeIntermediateChunkHandler` and `ChunkSplitter(` in code the codemod left alone.
- Check where ACT references are stored or validated for the new 162-character length.
