# Class: Status

Defined in: [bee-js/src/modules/status.ts:12](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/status.ts#L12)

Node status, health, version and chain/reserve state operations.

Accessed as `bee.status`.

## Constructors

### Constructor

> **new Status**(`context`): `Status`

Defined in: [bee-js/src/modules/status.ts:13](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/status.ts#L13)

#### Parameters

##### context

`BeeContext`

#### Returns

`Status`

## Methods

### get()

> **get**(`requestOptions?`): `Promise`\<[`DebugStatus`](../interfaces/DebugStatus.md)\>

Defined in: [bee-js/src/modules/status.ts:20](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/status.ts#L20)

Gets the general status of the node.

#### Parameters

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`DebugStatus`](../interfaces/DebugStatus.md)\>

***

### getChainState()

> **getChainState**(`requestOptions?`): `Promise`\<[`ChainState`](../interfaces/ChainState.md)\>

Defined in: [bee-js/src/modules/status.ts:106](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/status.ts#L106)

Gets chain state.

#### Parameters

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`ChainState`](../interfaces/ChainState.md)\>

***

### getHealth()

> **getHealth**(`requestOptions?`): `Promise`\<[`Health`](../interfaces/Health.md)\>

Defined in: [bee-js/src/modules/status.ts:29](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/status.ts#L29)

Gets the health of the node.

#### Parameters

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`Health`](../interfaces/Health.md)\>

***

### getNodeInfo()

> **getNodeInfo**(`requestOptions?`): `Promise`\<[`NodeInfo`](../interfaces/NodeInfo.md)\>

Defined in: [bee-js/src/modules/status.ts:47](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/status.ts#L47)

Gets mode information of the node.

#### Parameters

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`NodeInfo`](../interfaces/NodeInfo.md)\>

***

### getReadiness()

> **getReadiness**(`requestOptions?`): `Promise`\<[`Readiness`](../interfaces/Readiness.md)\>

Defined in: [bee-js/src/modules/status.ts:38](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/status.ts#L38)

Gets the readiness status of the node.

#### Parameters

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`Readiness`](../interfaces/Readiness.md)\>

***

### getReserveState()

> **getReserveState**(`requestOptions?`): `Promise`\<[`ReserveState`](../interfaces/ReserveState.md)\>

Defined in: [bee-js/src/modules/status.ts:97](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/status.ts#L97)

Gets reserve state.

#### Parameters

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`ReserveState`](../interfaces/ReserveState.md)\>

***

### getVersions()

> **getVersions**(`requestOptions?`): `Promise`\<[`BeeVersions`](../interfaces/BeeVersions.md)\>

Defined in: [bee-js/src/modules/status.ts:81](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/status.ts#L81)

Returns object with all versions specified by the connected Bee node (properties prefixed with `bee*`)
and versions that bee-js supports (properties prefixed with `supported*`).

#### Parameters

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<[`BeeVersions`](../interfaces/BeeVersions.md)\>

***

### isSupportedApiVersion()

> **isSupportedApiVersion**(`requestOptions?`): `Promise`\<`boolean`\>

Defined in: [bee-js/src/modules/status.ts:69](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/status.ts#L69)

Connects to a node and checks if its Main API version matches with the one that bee-js supports.

This should be the main way how to check compatibility for your app and Bee node.

#### Parameters

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<`boolean`\>

***

### isSupportedExactVersion()

> **isSupportedExactVersion**(`requestOptions?`): `Promise`\<`boolean`\>

Defined in: [bee-js/src/modules/status.ts:56](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/modules/status.ts#L56)

Connects to a node and checks if its version matches with the one that bee-js supports.

#### Parameters

##### requestOptions?

[`BeeRequestOptions`](../type-aliases/BeeRequestOptions.md)

Options for making requests, such as timeouts, custom HTTP agents, headers, etc.

#### Returns

`Promise`\<`boolean`\>
