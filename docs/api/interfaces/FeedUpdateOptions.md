# Interface: FeedUpdateOptions

Defined in: [bee-js/src/api/feed.ts:18](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/api/feed.ts#L18)

Raw HTTP calls for the `/feeds` endpoint.

## Properties

### after?

> `optional` **after**: `number` \| [`FeedIndex`](../classes/FeedIndex.md)

Defined in: [bee-js/src/api/feed.ts:42](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/api/feed.ts#L42)

Index of a known update to start the search for the latest update from, for example the
`feedIndex` of the last update the reader saw. Bee then probes forward from this index instead
of from 0, which makes lookups on long feeds cheaper. The result is still the latest update.
If there is no update at this index, Bee searches from 0.

Ignored when `index` is set. Requires Bee 2.8.4: older nodes search from 0 anyway, and answer
404 when there is no update at this index.

***

### ~~at?~~

> `optional` **at**: `number`

Defined in: [bee-js/src/api/feed.ts:26](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/api/feed.ts#L26)

Unix timestamp (seconds) to look up the feed update at, instead of the latest one.

#### Deprecated

Bee 2.8.4 removed timestamp lookups and returns the latest update regardless.
Read a specific update with `index` instead. `FeedReader` methods never sent this option;
only `bee.rollingFeed` reads forward it, for nodes older than 2.8.4.

***

### hasTimestamp?

> `optional` **hasTimestamp**: `boolean`

Defined in: [bee-js/src/api/feed.ts:47](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/api/feed.ts#L47)

Whether the first 8 bytes of the payload are a timestamp

***

### index?

> `optional` **index**: `number` \| [`FeedIndex`](../classes/FeedIndex.md)

Defined in: [bee-js/src/api/feed.ts:31](https://github.com/ethersphere/bee-js/blob/v14.0.0/src/api/feed.ts#L31)

Fetch specific previous Feed's update (default fetches latest update)
