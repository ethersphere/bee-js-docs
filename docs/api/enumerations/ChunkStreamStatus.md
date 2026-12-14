# Enumeration: ChunkStreamStatus

Defined in: [bee-js/src/chunk/stream-proto.ts:11](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/chunk/stream-proto.ts#L11)

Status of a reply on the chunk stream.

## Enumeration Members

### BAD\_REQUEST

> **BAD\_REQUEST**: `4`

Defined in: [bee-js/src/chunk/stream-proto.ts:18](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/chunk/stream-proto.ts#L18)

***

### BUSY

> **BUSY**: `5`

Defined in: [bee-js/src/chunk/stream-proto.ts:20](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/chunk/stream-proto.ts#L20)

The node's request queue is full. Retry with backoff.

***

### ERROR

> **ERROR**: `3`

Defined in: [bee-js/src/chunk/stream-proto.ts:17](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/chunk/stream-proto.ts#L17)

***

### NOT\_FOUND

> **NOT\_FOUND**: `2`

Defined in: [bee-js/src/chunk/stream-proto.ts:16](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/chunk/stream-proto.ts#L16)

The node does not have the chunk and the peers it asked did not return it. The chunk may still exist.

***

### OK

> **OK**: `1`

Defined in: [bee-js/src/chunk/stream-proto.ts:14](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/chunk/stream-proto.ts#L14)

***

### UNAVAILABLE

> **UNAVAILABLE**: `6`

Defined in: [bee-js/src/chunk/stream-proto.ts:22](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/chunk/stream-proto.ts#L22)

The node ran out of peers to ask. The chunk may or may not exist.

***

### UNSPECIFIED

> **UNSPECIFIED**: `0`

Defined in: [bee-js/src/chunk/stream-proto.ts:13](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/chunk/stream-proto.ts#L13)

Never sent by Bee.
