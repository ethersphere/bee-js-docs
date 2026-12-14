---
title: 'Variable: CHUNK_STREAM_SUBPROTOCOL'
description: 'const CHUNK_STREAM_SUBPROTOCOL: "bee-chunk-stream-v1" = ''bee-chunk-stream-v1'''
---

# Variable: CHUNK\_STREAM\_SUBPROTOCOL

> `const` **CHUNK\_STREAM\_SUBPROTOCOL**: `"bee-chunk-stream-v1"` = `'bee-chunk-stream-v1'`

Defined in: [bee-js/src/chunk/stream.ts:24](https://github.com/ethersphere/bee-js/blob/e562ad482060f1dbd8dfa5767e9aadbfead05668/src/chunk/stream.ts#L24)

WebSocket subprotocol of the `/chunks/stream` protocol. Bee nodes older than 2.8.4 serve an
upload-only stream on the same path and do not select it.
