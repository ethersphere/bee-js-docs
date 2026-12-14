# Function: getRedundancyStat()

> **getRedundancyStat**(`level`): `RedundancyStat`

Defined in: [core-sdk/src/erasure-coding/levels.ts:132](https://github.com/ethersphere/core-sdk/blob/a696e9b0fab3541845bfbc50c10a94777dab6209/src/erasure-coding/levels.ts#L132)

Looks up a single redundancy level's stats by name ('medium'/'strong'/
'insane'/'paranoid', case-insensitive) or by its numeric level (1-4).

## Parameters

### level

`string` | `number`

## Returns

`RedundancyStat`
