---
title: 'Class: Optional<T>'
description: 'value: T | null | undefined'
---

# Class: Optional\<T\>

Defined in: [bee-js/src/utils/optional.ts:3](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/optional.ts#L3)

## Type Parameters

### T

`T`

## Properties

### value

> **value**: `T` \| `null` \| `undefined`

Defined in: [bee-js/src/utils/optional.ts:4](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/optional.ts#L4)

## Methods

### getOrFallback()

> **getOrFallback**(`fn`): `T`

Defined in: [bee-js/src/utils/optional.ts:58](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/optional.ts#L58)

#### Parameters

##### fn

() => `T`

#### Returns

`T`

***

### getOrFallbackAsync()

> **getOrFallbackAsync**(`fn`): `Promise`\<`T`\>

Defined in: [bee-js/src/utils/optional.ts:62](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/optional.ts#L62)

#### Parameters

##### fn

() => `Promise`\<`T`\>

#### Returns

`Promise`\<`T`\>

***

### getOrThrow()

> **getOrThrow**(): `T`

Defined in: [bee-js/src/utils/optional.ts:66](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/optional.ts#L66)

#### Returns

`T`

***

### ifAbsent()

> **ifAbsent**(`fn`): `this`

Defined in: [bee-js/src/utils/optional.ts:42](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/optional.ts#L42)

#### Parameters

##### fn

() => `void`

#### Returns

`this`

***

### ifAbsentAsync()

> **ifAbsentAsync**(`fn`): `Promise`\<`Optional`\<`T`\>\>

Defined in: [bee-js/src/utils/optional.ts:50](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/optional.ts#L50)

#### Parameters

##### fn

() => `Promise`\<`void`\>

#### Returns

`Promise`\<`Optional`\<`T`\>\>

***

### ifPresent()

> **ifPresent**(`fn`): `this`

Defined in: [bee-js/src/utils/optional.ts:26](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/optional.ts#L26)

#### Parameters

##### fn

(`value`) => `void`

#### Returns

`this`

***

### ifPresentAsync()

> **ifPresentAsync**(`fn`): `Promise`\<`Optional`\<`T`\>\>

Defined in: [bee-js/src/utils/optional.ts:34](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/optional.ts#L34)

#### Parameters

##### fn

(`value`) => `Promise`\<`void`\>

#### Returns

`Promise`\<`Optional`\<`T`\>\>

***

### map()

> **map**\<`K`\>(`fn`): `Optional`\<`K`\>

Defined in: [bee-js/src/utils/optional.ts:18](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/optional.ts#L18)

#### Type Parameters

##### K

`K`

#### Parameters

##### fn

(`value`) => `K`

#### Returns

`Optional`\<`K`\>

***

### mapAsync()

> **mapAsync**\<`K`\>(`fn`): `Promise`\<`Optional`\<`K`\>\>

Defined in: [bee-js/src/utils/optional.ts:22](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/optional.ts#L22)

#### Type Parameters

##### K

`K`

#### Parameters

##### fn

(`value`) => `Promise`\<`K`\>

#### Returns

`Promise`\<`Optional`\<`K`\>\>

***

### empty()

> `static` **empty**\<`U`\>(): `Optional`\<`U`\>

Defined in: [bee-js/src/utils/optional.ts:10](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/optional.ts#L10)

#### Type Parameters

##### U

`U`

#### Returns

`Optional`\<`U`\>

***

### of()

> `static` **of**\<`U`\>(`value`): `Optional`\<`U`\>

Defined in: [bee-js/src/utils/optional.ts:6](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/utils/optional.ts#L6)

#### Type Parameters

##### U

`U`

#### Parameters

##### value

`U` | `null` | `undefined`

#### Returns

`Optional`\<`U`\>
