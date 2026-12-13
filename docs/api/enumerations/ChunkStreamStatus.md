# Enumeration: ChunkStreamStatus

Defined in: bee-js/src/chunk/stream-proto.ts:11

Status of a reply on the chunk stream.

## Enumeration Members

### BAD\_REQUEST

> **BAD\_REQUEST**: `4`

Defined in: bee-js/src/chunk/stream-proto.ts:18

***

### BUSY

> **BUSY**: `5`

Defined in: bee-js/src/chunk/stream-proto.ts:20

The node's request queue is full. Retry with backoff.

***

### ERROR

> **ERROR**: `3`

Defined in: bee-js/src/chunk/stream-proto.ts:17

***

### NOT\_FOUND

> **NOT\_FOUND**: `2`

Defined in: bee-js/src/chunk/stream-proto.ts:16

The node does not have the chunk and the peers it asked did not return it. The chunk may still exist.

***

### OK

> **OK**: `1`

Defined in: bee-js/src/chunk/stream-proto.ts:14

***

### UNAVAILABLE

> **UNAVAILABLE**: `6`

Defined in: bee-js/src/chunk/stream-proto.ts:22

The node ran out of peers to ask. The chunk may or may not exist.

***

### UNSPECIFIED

> **UNSPECIFIED**: `0`

Defined in: bee-js/src/chunk/stream-proto.ts:13

Never sent by Bee.
