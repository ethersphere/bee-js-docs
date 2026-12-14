# Class: Duration

Defined in: [bee-js/src/utils/duration.ts:4](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/duration.ts#L4)

## Properties

### ZERO

> `static` **ZERO**: `Duration`

Defined in: [bee-js/src/utils/duration.ts:6](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/duration.ts#L6)

## Methods

### isZero()

> **isZero**(): `boolean`

Defined in: [bee-js/src/utils/duration.ts:99](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/duration.ts#L99)

#### Returns

`boolean`

***

### represent()

> **represent**(): `string`

Defined in: [bee-js/src/utils/duration.ts:95](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/duration.ts#L95)

#### Returns

`string`

***

### toDays()

> **toDays**(): `number`

Defined in: [bee-js/src/utils/duration.ts:79](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/duration.ts#L79)

#### Returns

`number`

***

### toEndDate()

> **toEndDate**(`startDate?`): `Date`

Defined in: [bee-js/src/utils/duration.ts:91](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/duration.ts#L91)

#### Parameters

##### startDate?

`Date`

#### Returns

`Date`

***

### toHours()

> **toHours**(): `number`

Defined in: [bee-js/src/utils/duration.ts:75](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/duration.ts#L75)

#### Returns

`number`

***

### toSeconds()

> **toSeconds**(): `number`

Defined in: [bee-js/src/utils/duration.ts:71](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/duration.ts#L71)

#### Returns

`number`

***

### toWeeks()

> **toWeeks**(): `number`

Defined in: [bee-js/src/utils/duration.ts:83](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/duration.ts#L83)

#### Returns

`number`

***

### toYears()

> **toYears**(): `number`

Defined in: [bee-js/src/utils/duration.ts:87](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/duration.ts#L87)

#### Returns

`number`

***

### fromDays()

> `static` **fromDays**(`days`): `Duration`

Defined in: [bee-js/src/utils/duration.ts:28](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/duration.ts#L28)

#### Parameters

##### days

`number`

#### Returns

`Duration`

***

### fromEndDate()

> `static` **fromEndDate**(`endDate`, `startDate?`): `Duration`

Defined in: [bee-js/src/utils/duration.ts:40](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/duration.ts#L40)

#### Parameters

##### endDate

`Date`

##### startDate?

`Date`

#### Returns

`Duration`

***

### fromHours()

> `static` **fromHours**(`hours`): `Duration`

Defined in: [bee-js/src/utils/duration.ts:24](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/duration.ts#L24)

#### Parameters

##### hours

`number`

#### Returns

`Duration`

***

### fromMilliseconds()

> `static` **fromMilliseconds**(`milliseconds`): `Duration`

Defined in: [bee-js/src/utils/duration.ts:16](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/duration.ts#L16)

#### Parameters

##### milliseconds

`number`

#### Returns

`Duration`

***

### fromSeconds()

> `static` **fromSeconds**(`seconds`): `Duration`

Defined in: [bee-js/src/utils/duration.ts:20](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/duration.ts#L20)

#### Parameters

##### seconds

`number`

#### Returns

`Duration`

***

### fromWeeks()

> `static` **fromWeeks**(`weeks`): `Duration`

Defined in: [bee-js/src/utils/duration.ts:32](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/duration.ts#L32)

#### Parameters

##### weeks

`number`

#### Returns

`Duration`

***

### fromYears()

> `static` **fromYears**(`years`): `Duration`

Defined in: [bee-js/src/utils/duration.ts:36](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/duration.ts#L36)

#### Parameters

##### years

`number`

#### Returns

`Duration`

***

### parseFromString()

> `static` **parseFromString**(`duration`): `Duration`

Defined in: [bee-js/src/utils/duration.ts:67](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/duration.ts#L67)

Parses a duration string and returns a `Duration` instance.

Case insensitive. E.g. both `"28h"` and `"1D"` are valid.

Whitespaces are ignored. E.g. both `"5 d"` and `"2weeks"` are valid.

Decimal numbers are supported. E.g. `"1.5h"` is valid.

Supported units:

- ms, milli, millis, millisecond, milliseconds
- s, sec, second, seconds
- m, min, minute, minutes
- h, hour, hours
- d, day, days
- w, week, weeks
- month, months
- y, year, years

#### Parameters

##### duration

`string`

A string representing a duration

#### Returns

`Duration`

a `Duration` instance
