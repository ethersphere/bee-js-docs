# Class: Connectivity

Defined in: [bee-js/src/modules/connectivity.ts:13](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/connectivity.ts#L13)

Peer, topology and network connectivity operations.

Accessed as `bee.connectivity`.

## Constructors

### Constructor

> **new Connectivity**(`context`): `Connectivity`

Defined in: [bee-js/src/modules/connectivity.ts:14](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/connectivity.ts#L14)

#### Parameters

##### context

`BeeContext`

#### Returns

`Connectivity`

## Methods

### checkConnection()

> **checkConnection**(`requestOptions?`): `Promise`\<`void`\>

Defined in: [bee-js/src/modules/connectivity.ts:22](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/connectivity.ts#L22)

Pings the Bee node to see if there is a live Bee node on the given URL.

#### Parameters

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<`void`\>

#### Throws

If connection was not successful throw error

***

### connect()

> **connect**(`multiaddress`, `requestOptions?`): `Promise`\<[`PeerAddress`](../classes/PeerAddress.md)\>

Defined in: [bee-js/src/modules/connectivity.ts:96](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/connectivity.ts#L96)

Connects the Bee node to a peer by its underlay multiaddress, for example to reach a BPS broker
that is not yet among the node's peers. The peer's own `getNodeAddresses()` lists its underlays.

Bee rejects the call with `500 already connected` when the peer is already connected, so check
[getPeers](#getpeers) for the peer's overlay first when the connection may already exist.

#### Parameters

##### multiaddress

`string`

Underlay address of the peer, e.g. `/ip4/203.0.113.5/tcp/1634/p2p/QmPeerId`.

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`PeerAddress`](../classes/PeerAddress.md)\>

Overlay address of the connected peer.

***

### getBlocklist()

> **getBlocklist**(`requestOptions?`): `Promise`\<[`Peer`](../interfaces/Peer.md)[]\>

Defined in: [bee-js/src/modules/connectivity.ts:72](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/connectivity.ts#L72)

Fetches the list of blocked peers for this node.

#### Parameters

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`Peer`](../interfaces/Peer.md)[]\>

***

### getNodeAddresses()

> **getNodeAddresses**(`requestOptions?`): `Promise`\<[`NodeAddresses`](../interfaces/NodeAddresses.md)\>

Defined in: [bee-js/src/modules/connectivity.ts:63](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/connectivity.ts#L63)

Fetches the overlay, underlay, Ethereum, and other addresses of the Bee node.

#### Parameters

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`NodeAddresses`](../interfaces/NodeAddresses.md)\>

***

### getPeers()

> **getPeers**(`requestOptions?`): `Promise`\<[`Peer`](../interfaces/Peer.md)[]\>

Defined in: [bee-js/src/modules/connectivity.ts:81](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/connectivity.ts#L81)

Gets list of peers for this node.

#### Parameters

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`Peer`](../interfaces/Peer.md)[]\>

***

### getTopology()

> **getTopology**(`requestOptions?`): `Promise`\<[`Topology`](../interfaces/Topology.md)\>

Defined in: [bee-js/src/modules/connectivity.ts:121](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/connectivity.ts#L121)

Fetches topology and connectivity information of the Bee node.

#### Parameters

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`Topology`](../interfaces/Topology.md)\>

***

### isConnected()

> **isConnected**(`requestOptions?`): `Promise`\<`boolean`\>

Defined in: [bee-js/src/modules/connectivity.ts:32](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/connectivity.ts#L32)

Pings the Bee node to see if there is a live Bee node on the given URL.

#### Parameters

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<`boolean`\>

true if successful, false on error

***

### isGateway()

> **isGateway**(`requestOptions?`): `Promise`\<`boolean`\>

Defined in: [bee-js/src/modules/connectivity.ts:50](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/connectivity.ts#L50)

Checks the `/gateway` endpoint to see if the remote API is a gateway.

Do note that this is not a standard way to check for gateway nodes,
but some of the gateway tooling expose this endpoint.

#### Parameters

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<`boolean`\>

***

### ping()

> **ping**(`peer`, `requestOptions?`): `Promise`\<[`PingResponse`](../interfaces/PingResponse.md)\>

Defined in: [bee-js/src/modules/connectivity.ts:131](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/connectivity.ts#L131)

Pings a specific peer to check its availability.

#### Parameters

##### peer

Overlay address of the peer to be pinged.

`string` | [`PeerAddress`](../classes/PeerAddress.md)

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`PingResponse`](../interfaces/PingResponse.md)\>

***

### removePeer()

> **removePeer**(`peer`, `requestOptions?`): `Promise`\<[`RemovePeerResponse`](../interfaces/RemovePeerResponse.md)\>

Defined in: [bee-js/src/modules/connectivity.ts:110](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/connectivity.ts#L110)

Disconnects from a specific peer.

#### Parameters

##### peer

Overlay address of the peer to be removed.

`string` | [`PeerAddress`](../classes/PeerAddress.md)

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`RemovePeerResponse`](../interfaces/RemovePeerResponse.md)\>
