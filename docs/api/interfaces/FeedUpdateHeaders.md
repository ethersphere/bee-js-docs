# Interface: FeedUpdateHeaders

Defined in: [bee-js/src/api/feed.ts:49](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/api/feed.ts#L49)

## Extended by

- [`FeedPayloadResult`](FeedPayloadResult.md)
- [`FeedReferenceResult`](FeedReferenceResult.md)

## Properties

### feedIndex

> **feedIndex**: [`FeedIndex`](../classes/FeedIndex.md)

Defined in: [bee-js/src/api/feed.ts:53](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/api/feed.ts#L53)

The current feed's index

***

### feedIndexNext?

> `optional` **feedIndexNext**: [`FeedIndex`](../classes/FeedIndex.md)

Defined in: [bee-js/src/api/feed.ts:59](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/api/feed.ts#L59)

The feed's index for next update.
Only set for the latest update. If update is fetched using previous index, then this is an empty string.
