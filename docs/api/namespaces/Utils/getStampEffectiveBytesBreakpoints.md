# Function: getStampEffectiveBytesBreakpoints()

> **getStampEffectiveBytesBreakpoints**(`encryption`, `erasureCodeLevel?`): `Map`\<`number`, `number`\>

Defined in: [core-sdk/src/stamper/capacity.ts:379](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/stamper/capacity.ts#L379)

Returns the effective size (in bytes) for every depth in the supported
breakpoint range (17..34), keyed by depth.

## Parameters

### encryption

`boolean`

### erasureCodeLevel?

`number`

## Returns

`Map`\<`number`, `number`\>
