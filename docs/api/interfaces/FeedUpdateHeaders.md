# Interface: FeedUpdateHeaders

Defined in: [bee-js/src/api/feed.ts:50](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/api/feed.ts#L50)

## Extended by

- [`FeedPayloadResult`](FeedPayloadResult.md)
- [`FeedReferenceResult`](FeedReferenceResult.md)

## Properties

### feedIndex

> **feedIndex**: [`FeedIndex`](../classes/FeedIndex.md)

Defined in: [bee-js/src/api/feed.ts:54](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/api/feed.ts#L54)

The current feed's index

***

### feedIndexNext?

> `optional` **feedIndexNext**: [`FeedIndex`](../classes/FeedIndex.md)

Defined in: [bee-js/src/api/feed.ts:60](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/api/feed.ts#L60)

The feed's index for next update.
Only set for the latest update. If update is fetched using previous index, then this is an empty string.
