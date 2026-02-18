# overlay

The overlay module implements stellar-core's peer-to-peer networking layer. It manages TCP connections between nodes, handles authenticated message exchange, controls flood-message propagation with flow control and back-pressure, and coordinates network-wide topology surveys.

## Key Files

- [Peer.pc.md](Peer.pc.md) — Core peer abstraction: lifecycle state machine, message dispatch, authentication handshake, and flow control
- [OverlayManagerImpl.pc.md](OverlayManagerImpl.pc.md) — Top-level overlay orchestrator: manages peer lists, connection lifecycle, DNS resolution, and flood routing
- [TCPPeer.pc.md](TCPPeer.pc.md) — TCP transport layer: async socket I/O, XDR framing, buffered reads/writes, and graceful shutdown
- [FlowControl.pc.md](FlowControl.pc.md) — Per-peer flow control with priority queues, message/byte capacity tracking, and back-pressure via SEND_MORE
- [PeerManager.pc.md](PeerManager.pc.md) — SQLite-backed peer address persistence with failure tracking, back-off, and random peer selection
- [Floodgate.pc.md](Floodgate.pc.md) — Flood message deduplication and broadcast: pull-mode adverts for transactions, push-mode for other types
- [PeerAuth.pc.md](PeerAuth.pc.md) — ECDH key exchange, HMAC-based MAC key derivation, and hourly certificate rotation

- [FlowControlCapacity.pc.md](FlowControlCapacity.pc.md) — Message-count and byte-count capacity tracking for flow control
- [Hmac.pc.md](Hmac.pc.md) — HMAC authentication of messages with sequence number verification
- [ItemFetcher.pc.md](ItemFetcher.pc.md) — Hash-based fetch tracking for SCP items (tx sets, quorum sets) with per-item Trackers
- [Tracker.pc.md](Tracker.pc.md) — Single-item fetch driver with latency-biased peer selection and exponential back-off
- [TxAdverts.pc.md](TxAdverts.pc.md) — Outgoing/incoming transaction hash advert batching for pull-mode flooding
- [TxDemandsManager.pc.md](TxDemandsManager.pc.md) — Pull-mode demand cycle: decides whether to demand, retry, or discard advertised transactions
- [PeerBareAddress.pc.md](PeerBareAddress.pc.md) — Peer network address representation (IPv4 + port) with DNS resolution
- [PeerDoor.pc.md](PeerDoor.pc.md) — Inbound TCP connection listener that hands accepted sockets to the overlay manager
- [BanManagerImpl.pc.md](BanManagerImpl.pc.md) — SQLite-backed node ban list management
- [RandomPeerSource.pc.md](RandomPeerSource.pc.md) — Cached random peer source filtered by failure count and peer type
- [SurveyManager.pc.md](SurveyManager.pc.md) — Network topology survey coordinator with curve25519 encryption and signature verification
- [SurveyDataManager.pc.md](SurveyDataManager.pc.md) — Time-sliced survey lifecycle management (INACTIVE → COLLECTING → REPORTING)
- [SurveyMessageLimiter.pc.md](SurveyMessageLimiter.pc.md) — Rate-limiting for survey messages with per-surveyor request caps
- [OverlayMetrics.pc.md](OverlayMetrics.pc.md) — Registration of all overlay metric counters, meters, timers, and histograms
- [OverlayUtils.pc.md](OverlayUtils.pc.md) — Shared utility for error logging with test-mode exception throwing
- [PeerSharedKeyId.pc.md](PeerSharedKeyId.pc.md) — Equality and hashing for ECDH shared key identifiers

## Architecture

The overlay is organized around `OverlayManagerImpl`, which orchestrates peer connections and message routing. Each peer connection is represented by a `Peer` (state machine) backed by `TCPPeer` (transport), with `PeerAuth`/`Hmac` handling the authenticated key exchange. Flow control (`FlowControl` + `FlowControlCapacity`) applies back-pressure across four priority-ordered outbound queues. Transaction propagation uses a pull-mode protocol (`Floodgate` → `TxAdverts` → `TxDemandsManager`), while SCP items are fetched on-demand via `ItemFetcher`/`Tracker`. The survey subsystem (`SurveyManager`, `SurveyDataManager`, `SurveyMessageLimiter`) enables network-wide topology data collection.

## All Files

| File | Description |
|------|-------------|
| [BanManagerImpl.pc.md](BanManagerImpl.pc.md) | SQLite-backed node ban list management |
| [Floodgate.pc.md](Floodgate.pc.md) | Flood message deduplication and broadcast (pull-mode adverts, push-mode for others) |
| [FlowControl.pc.md](FlowControl.pc.md) | Per-peer flow control with priority queues and SEND_MORE back-pressure |
| [FlowControlCapacity.pc.md](FlowControlCapacity.pc.md) | Message-count and byte-count capacity tracking for flow control |
| [Hmac.pc.md](Hmac.pc.md) | HMAC authentication with sequence number verification |
| [ItemFetcher.pc.md](ItemFetcher.pc.md) | Hash-indexed fetch tracking for SCP items (tx sets, quorum sets) |
| [OverlayManagerImpl.pc.md](OverlayManagerImpl.pc.md) | Top-level overlay orchestrator: peer lifecycle, flood routing, DNS resolution |
| [OverlayMetrics.pc.md](OverlayMetrics.pc.md) | Registration of all overlay metric counters, meters, timers, and histograms |
| [OverlayUtils.pc.md](OverlayUtils.pc.md) | Shared utility for error logging with test-mode exception throwing |
| [Peer.pc.md](Peer.pc.md) | Core peer abstraction: state machine, message dispatch, and authentication |
| [PeerAuth.pc.md](PeerAuth.pc.md) | ECDH key exchange, MAC key derivation, and hourly certificate rotation |
| [PeerBareAddress.pc.md](PeerBareAddress.pc.md) | Peer network address (IPv4 + port) with DNS resolution support |
| [PeerDoor.pc.md](PeerDoor.pc.md) | Inbound TCP listener that hands accepted sockets to the overlay manager |
| [PeerManager.pc.md](PeerManager.pc.md) | SQLite-backed peer persistence with failure tracking and back-off |
| [PeerSharedKeyId.pc.md](PeerSharedKeyId.pc.md) | Equality and hashing for ECDH shared key identifiers |
| [RandomPeerSource.pc.md](RandomPeerSource.pc.md) | Cached random peer source filtered by failure count and peer type |
| [SurveyDataManager.pc.md](SurveyDataManager.pc.md) | Time-sliced survey lifecycle (INACTIVE → COLLECTING → REPORTING) |
| [SurveyManager.pc.md](SurveyManager.pc.md) | Network topology survey with curve25519 encryption and signature verification |
| [SurveyMessageLimiter.pc.md](SurveyMessageLimiter.pc.md) | Rate-limiting for survey messages with per-surveyor request caps |
| [TCPPeer.pc.md](TCPPeer.pc.md) | TCP transport: async socket I/O, XDR framing, and flow-control throttling |
| [Tracker.pc.md](Tracker.pc.md) | Single-item fetch driver with latency-biased peer selection and back-off |
| [TxAdverts.pc.md](TxAdverts.pc.md) | Transaction hash advert batching for pull-mode flooding |
| [TxDemandsManager.pc.md](TxDemandsManager.pc.md) | Pull-mode demand cycle: demand, retry, or discard advertised transactions |
