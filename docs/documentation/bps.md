---
title: Pub/Sub (BPS)
id: bps
slug: /bps
sidebar_label: Pub/Sub (BPS)
description: Publish and subscribe to live message channels that a broker node relays, with bee.messaging.bpsPublish and bee.messaging.bpsSubscribe.
---

BPS channels carry live messages from publishers to any number of subscribers. A broker node relays them: publishers and subscribers each open a WebSocket to their own Bee node, which forwards the traffic to and from the broker.

A channel is identified by two values:

- The **principal**, the Ethereum address that owns the channel. Its key signs the channel's messages, or names other keys that may publish.
- The **topic**, a 32-byte `Topic`, so one principal can run many channels.

Every message is a single owner chunk signed by its publisher. Subscribers can check the signatures themselves with the `verify` option instead of trusting their node.

BPS needs Bee 2.8.4 or later. Publishing does not use a postage batch, and neither publishers nor subscribers have to run a full node. For messaging that does not depend on a broker, see [PSS](./pss.md) and [GSOC](./gsoc.md).

## Requirements

- A Bee node for your application, running Bee 2.8.4 or later. Ultra-light nodes work.
- A broker: a Bee node started with `bps-broker: true`. You need its overlay address, which `bee.connectivity.getNodeAddresses()` returns as `overlay` when run against the broker.
- Your node must be connected to the broker as a peer. Bee does not dial the broker for you, and opening a channel through a broker that is not a peer fails with `peer not found`. See [Connect to the broker](#connect-to-the-broker).
- To publish, the private key of the principal or of a publisher the principal has added to the channel's roster.

## Connect to the broker

Connect your node to the broker with `bee.connectivity.connect`, passing one of the broker's public underlay addresses. Run against the broker, `bee.connectivity.getNodeAddresses()` lists them as `underlay`. Bee rejects `connect` with `500 already connected` when the broker is already a peer, so check the peer list first:

```js
const brokerOverlay = 'f0a2c91f7e0b4c4e2a1b6d51e1b9d8c03a3c9a4f2b7d0e6c5a4b3c2d1e0f9a8b'
const brokerUnderlay = '/ip4/203.0.113.5/tcp/1634/p2p/QmeypNMzACyMWVk5X5cTNKaKPSyLMxvTd2ofrUH1asACVB'

const peers = await bee.connectivity.getPeers()

if (!peers.some(peer => peer.address === brokerOverlay)) {
  await bee.connectivity.connect(brokerUnderlay)
}
```

`connect` resolves to the overlay address of the connected peer, which is the value to pass as `broker`.

## Subscribe to a channel

`bee.messaging.bpsSubscribe` opens the subscription immediately and returns a `BpsSubscription`. The handler needs all three callbacks:

```js
import { Bee, EthAddress, Topic } from '@ethersphere/bee-js'

const bee = new Bee('http://localhost:1633')

const principal = new EthAddress('0x8d3766440f0d7b949a5e32995d09619a7f86e632')
const topic = Topic.fromString('my-app/announcements')
const broker = 'f0a2c91f7e0b4c4e2a1b6d51e1b9d8c03a3c9a4f2b7d0e6c5a4b3c2d1e0f9a8b'

const subscription = bee.messaging.bpsSubscribe(
  principal,
  topic,
  {
    onMessage: message => {
      console.log(`#${message.index} from ${message.publisher.toHex()}: ${message.payload.toUtf8()}`)
    },
    onError: error => console.error('subscription error:', error.message),
    onClose: (_subscription, event) => {
      console.log('subscription closed:', event.code, event.reason)

      if (event.ended) {
        console.log('the principal ended the channel')
      }
    },
  },
  { broker },
)

// Later, to stop listening:
// subscription.cancel()
```

Each `BpsMessage` has the `publisher` address, its `index` and the `payload` as `Bytes`.

### Resuming a subscription

A subscription records how far it has read in `subscription.position`. When the connection drops, pass that position to a new subscription to continue where the old one stopped, without receiving messages twice:

```js
let subscription

function subscribe(position) {
  subscription = bee.messaging.bpsSubscribe(principal, topic, {
    onMessage: message => console.log(message.payload.toUtf8()),
    onError: error => console.error(error.message),
    onClose: (closed, event) => {
      if (!event.ended) {
        setTimeout(() => subscribe(closed.position), 1000)
      }
    },
  }, { broker, position })
}

subscribe()
```

Do not resubscribe after a close event with `ended: true`. The principal has ended the channel, and `bpsSubscribe` throws `bps channel has ended` for a position that has seen the end.

## Publish to a channel

`bee.messaging.bpsPublish` resolves once the broker has authenticated the publisher. It signs with the `signer` option, or with the signer of the `Bee` instance when the option is omitted:

```js
import { Bee, PrivateKey, Topic } from '@ethersphere/bee-js'

const signer = new PrivateKey('0x634fb5a872396d9693e5c9f9d7233cfa93f395c093371017ff44aa9ae6564cdd')
const bee = new Bee('http://localhost:1633', { signer })

const principal = signer.publicKey().address()
const topic = Topic.fromString('my-app/announcements')
const broker = 'f0a2c91f7e0b4c4e2a1b6d51e1b9d8c03a3c9a4f2b7d0e6c5a4b3c2d1e0f9a8b'

const publisher = await bee.messaging.bpsPublish(principal, topic, { broker })

publisher.send('first message')
publisher.send('second message')

console.log('next index:', publisher.nextIndex)

// Closes this publisher's connection; the channel stays open
publisher.cancel()
```

`send` accepts a string, `Uint8Array` or `Bytes`, and returns the index it used. It throws when the publisher is no longer connected.

Indexes must never be reused. When a publisher reconnects, persist `publisher.nextIndex` and pass it back as the `index` option:

```js
const publisher = await bee.messaging.bpsPublish(principal, topic, { broker, index: savedNextIndex })
```

Pass a handler as the fourth argument to receive the channel's messages on the publisher connection as well, and to learn when it closes. With `heartbeat` set to a number of milliseconds, the publisher re-authenticates at that interval so the broker keeps an idle channel open (see [Broker limits](#broker-limits)). An `AbortSignal` in `signal` cancels a `bpsPublish` call that has not authenticated yet.

### Ending a channel

The principal can end the channel for everyone:

```js
publisher.end()
```

Subscribers receive a close event with code `BpsCloseCode.EndOfStream` and `ended: true`.

## Publishing from several keys

The principal can let other keys publish on its channel by naming their addresses in a roster. Only the principal can set the roster, either when it connects or later:

```js
const publisher = await bee.messaging.bpsPublish(principal, topic, {
  broker,
  roster: ['0x1f4a2c0e8b7d6a5f4e3d2c1b0a9f8e7d6c5b4a39'],
})

// Replace the roster later
publisher.setRoster(['0x1f4a2c0e8b7d6a5f4e3d2c1b0a9f8e7d6c5b4a39', '0x2e5b3d1f9c8e7b6a5f4e3d2c1b0a9f8e7d6c5b4a'])
```

The roster cannot name the principal or the same address twice. Like message indexes, roster updates are numbered: persist `publisher.nextRosterIndex` and pass it back as `rosterIndex` when the principal reconnects.

A rostered key publishes with its own signer, under the principal's address:

```js
const seat = await bee.messaging.bpsPublish(principal, topic, { broker, signer: seatPrivateKey })
seat.send('hello from a rostered publisher')
```

Subscribers learn about roster changes through the optional `onRoster` callback of the handler, which receives the new list of addresses.

## Broker limits

A broker limits the resources each channel and each node may use. With Bee's default settings:

| Limit | Default |
| ----- | ------- |
| Streams per channel from one node, counting both subscriptions and publishers | 2 |
| Publisher streams per address per channel | 2 |
| Channels per node connected to the broker | 16 |
| Subscribers per channel | 1024 |
| Channels per broker | 512 |
| Idle time before the broker drops a channel | 10 minutes |

The first limit matters when one Bee node serves several parts of an application: it can hold, for example, one subscription and one publisher on the same channel, and a third stream is refused. A refused `bpsSubscribe` closes with code `4003` and a reason containing `join FULL`, and a refused `bpsPublish` rejects with the same reason.

## Close codes

The `code` of a close event is a WebSocket close code. These are the ones specific to BPS, available as the `BpsCloseCode` enum:

| Code | Name | Meaning |
| ---- | ---- | ------- |
| 1001 | `NodeShuttingDown` | The Bee node is shutting down. |
| 1009 | `FrameTooLarge` | A message exceeded the maximum frame size. |
| 4001 | `InvalidSoc` | A chunk failed validation. |
| 4002 | `InvalidMessage` | A frame could not be parsed. |
| 4003 | `BrokerGone` | The stream to the broker closed, including when the broker refused to join it because a limit was reached. |
| 4004 | `EndOfStream` | The principal ended the channel. |
| 4005 | `AuthTimeout` | The publisher did not authenticate in time. |
