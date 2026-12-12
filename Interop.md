## Interop Matrix

The current editable interop spreadsheet/matrix is located  [here](https://docs.google.com/spreadsheets/d/1uBVmUWdm-UZeEQQlPMBSNOa2L7xDwc7cTXwTXX8fSfw)

## Interop Runner

There is now a framework for automating interop testing with a goal of eventually replacing the manually updated spreadsheet.

Please see https://github.com/englishm/moq-interop-runner/ for details.

## MoQT Implementations

Include language, client/server/relay, source code link if available, optional affiliation

### 1. Google Quiche

Language: C++

Role: Relay (Webtransport only, SUBSCRIBE, SUBSCRIBE_NAMESPACE, and PUBLISH_NAMESPACE only)

Role: moq-chat client (same restrictions)

Source Code: https://github.com/google/quiche/tree/main/quiche/quic/moqt

Draft support: moq-transport-18

Documentation: https://github.com/google/quiche/README.md

Location: The relay is often running at https://quichemoq.dev:443 (any path will work). Ping
@Martin Duke on slack if it's not running.

### 2.  moxygen

Language: C++

Roles: Client/Server and generic relay

Source:  https://github.com/facebookexperimental/moxygen

URL: https://fb.mvfst.net:9448/moq-relay or moqt://fb.mvfst.net:9448

Supports Version: 12, 13, 14 and will ALPN with draft-15 but support is not complete.

### 3. moq-rs

Language: Rust

Roles: Client/Server Publisher/Subscriber, and Relay, media application using a CMAF-based streaming format w/ JSON catalog

Source: https://github.com/cloudflare/moq-rs

(Moved from englishm/moq-rs which was originally forked from kixelated/moq-rs to maintain compatibility with MoQ WG drafts)

Multiple protocol versions are not supported simultaneously, but implementations supporting older draft versions are maintained in branches:

- [draft-04](https://github.com/englishm/moq-rs/tree/draft-ietf-moq-transport-04)
- [draft-05](https://github.com/englishm/moq-rs/tree/draft-ietf-moq-transport-05)
- ...
- [draft-07](https://github.com/englishm/moq-rs/tree/draft-ietf-moq-transport-07)

draft-14 support is on main

Public relay currently running draft-14: `interop-relay.cloudflare.mediaoverquic.com` port `443` (supports both WebTransport and raw QUIC)

### 4. moq-js

Language: Typescript

Roles: Client Publisher, Client Subscriber, media application using a CMAF-based streaming format w/ JSON catalog

Source: https://github.com/englishm/moq-js

draft-05 in progress: https://github.com/englishm/moq-js/pull/1

(Forked from kixelated/moq-rs to maintain compatibility with MoQ WG drafts)

### 5. moqtransport

Language: Go

Roles: Client/Server

Source: https://github.com/mengelbart/moqtransport

### 6. moq-wasm

Language: Rust

Roles: Client/Server and Relay

Source: https://github.com/nttcom/moq-wasm

### 7. libquicr

Language: c++

Roles: Client/Server API library

Source: https://github.com/Quicr/libquicr

Description: Library for both clients and servers to implement MOQT

API Docs: https://www.quicr.org

### 8. MOQ Encoder-Player

Language: Javascript (Web based)

Roles: Client (Publisher and Subscriber for media applications)

Source: https://github.com/facebookexperimental/moq-encoder-player

### 9. aiomoqt (draft-16, draft-18, draft-20, draft-22)

Language: Python (asyncio)

Roles: Client (Publisher and Subscriber), Server (Publisher and Subscriber), Relay, Protocol API, media packaging (MSF, LOC, CMSF)

Source: https://github.com/gmarzot/aiomoqt

Package: https://pypi.org/project/aiomoqt/

Protocols: raw QUIC and WebTransport. Draft-14 is deprecated and is removed in 0.15.0.


### 10. moqtail (draft-10)

Language: Typescript

Roles: Client Publisher, Client Subscriber, video/audio streaming with moq-mi packaging

Source: https://github.com/kota-yata/moqtail

### 11. imquic

Language: C

Roles: Client/Server Publisher/Subscriber, and Relay, library, with demo applications

Source: https://github.com/meetecho/imquic

Support for multiple protocol versions, from v11 to v16

Location: The relay is often running at [https://lminiero.it:9000](https://lminiero.it:9000/) (any path will work). Ping @Lorenzo Miniero on slack if it's not running

### 12. XQUIC

Language: C

Roles:Client/Server Publisher/Subscriber, and Relay, library, with demo applications

Source: 

https://github.com/alibaba/xquic stable branch

https://github.com/alibaba/xquic/tree/moq-dev dev branch 

Support draft-14/15(WIP) in dev branch, and support draft-05 in stable branch.

### 13. MOQtail

Language: Rust, Typescript

Roles: Publisher, Subscriber, and Relay

Source: https://github.com/moqtail/moqtail

Support: draft-14

Demos: https://moqtail.dev

### 14. LAPS

Language: C++

Roles: Relay with peering

Source: https://github.com/quicr/laps

Support: Latest MOQT

### 15. moq.dev
- **Language**: Rust + Typescript
- **Roles**: All
- **Source**: https://github.com/moq-dev/moq
- **Drafts**: 14-16
- **Protocols**: WebTransport, QUIC, WebSocket\*
- **Relay**: https://cdn.moq.dev/anon
- **Demo**: https://moq.dev

### 16. moqx
- **Language**: C++
- **Roles**: Relay, with object cache, upstream relays and MoQ Cluster meshes
- **Source**: https://github.com/openmoq/moqx
- **Affiliation**: OpenMOQ
- **Drafts**: 16, 18, 22 (negotiated over ALPN; draft-22 support is partial)
- **Protocols**: raw QUIC and WebTransport (mvfst or picoquic), QMux over TCP
- **Relay**: `moqt://moqx-main.ci.openmoq.org:4433` and `https://moqx-main.ci.openmoq.org:4433/moq-relay` (deployed from main)
- **Container image**: `ghcr.io/openmoq/moqx`
- **Notes**: Built on moxygen. LocalForwarder mode serves each subscriber from its own IO thread, so fan-out scales across cores.

## Applications built on moqt

Include documentation/specification for how the application works, link to server

1. moq-chat (https://afrind.github.io/draft-frindell-moq-chat/draft-frindell-moq-chat.html)
2. hang.live (https://hang.live)
3. video-streaming-demo (https://github.com/kota-yata/media-over-quic-experiment)
4. Web based live streaming encoder (https://github.com/facebookexperimental/moq-encoder-player)
6. Web based video conference demo (https://github.com/facebookexperimental/moq-encoder-player)
7. Norsk (https://norsk.video) (proprietary, has experimental support for MoQ as an output)
8. Quicr-mac - Video conferencing over MoQ on Mac/iOS (https://github.com/Quicr/quicr-mac)