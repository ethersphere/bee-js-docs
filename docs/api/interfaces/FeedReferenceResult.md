# Interface: FeedReferenceResult

Defined in: [bee-js/src/api/feed.ts:67](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/api/feed.ts#L67)

## Extends

- [`FeedUpdateHeaders`](FeedUpdateHeaders.md)

## Properties

### feedIndex

> **feedIndex**: [`FeedIndex`](../classes/FeedIndex.md)

Defined in: [bee-js/src/api/feed.ts:54](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/api/feed.ts#L54)

The current feed's index

#### Inherited from

[`FeedUpdateHeaders`](FeedUpdateHeaders.md).[`feedIndex`](FeedUpdateHeaders.md#feedindex)

***

### feedIndexNext?

> `optional` **feedIndexNext**: [`FeedIndex`](../classes/FeedIndex.md)

Defined in: [bee-js/src/api/feed.ts:60](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/api/feed.ts#L60)

The feed's index for next update.
Only set for the latest update. If update is fetched using previous index, then this is an empty string.

#### Inherited from

[`FeedUpdateHeaders`](FeedUpdateHeaders.md).[`feedIndexNext`](FeedUpdateHeaders.md#feedindexnext)

***

### reference

> **reference**: [`Reference`](../classes/Reference.md)

Defined in: [bee-js/src/api/feed.ts:68](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/api/feed.ts#L68)
