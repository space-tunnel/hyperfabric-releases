# HyperFabric: Architecture of a Cross-Platform Multi-Link Communication Gateway and Cooperative WAN Pool

**Release Edition:** v1.0.0 (Architecture Specification -- Technical Overview Only)

## Abstract

Modern personal devices routinely possess multiple simultaneous network interfaces--including USB tethering or forwarding links, wired Ethernet, infrastructure Wi-Fi, Wi-Fi Direct or hotspot radios, Bluetooth Classic, Bluetooth Low Energy (BLE), and optional cellular WAN radios--yet standard applications bind to a single OS-selected interface per connection. This paper documents the software architecture and component composition of **HyperFabric v1.0.0**, a symmetric cross-platform communication gateway written in Rust with native Windows (Tauri v2) and Android (Kotlin and Jetpack Compose) front-ends. HyperFabric separates control signaling from bulk payload transfer across a selectable channel bitmask, pairs switching-first interactive transport with non-overlapping bulk striping, bridges unmodified applications through Layer-3 virtual network interfaces and Enact-As compatibility layers, and layers cooperative multi-device WAN proxy pooling above the transport core without relying on cloud relays. This document intentionally describes system architecture, protocol roles, and engineering design exclusively, deferring quantitative evaluation to subsequent work.

## 1. Design Principles

HyperFabric v1.0.0 is organized around seven architectural commitments:

1. **Zero payload duplication:** Payload data is not redundantly duplicated across links; reliability relies on Selective Acknowledgments (`SACK`), integrity verification via **BLAKE3**, and link failover switching.
2. **Explicit channel control:** Every session carries a live `ChannelMask` bitmask allowing optional interfaces (such as metered cellular links) to be toggled independently.
3. **Structured auxiliary control plane:** Constrained auxiliary links carry strict-priority control signaling, metadata blueprints, and opportunistic micro-payload segments rather than sitting idle.
4. **Role-separated traffic classes:** Interactive traffic follows a single selected active path with failover switching, while bulk transfers partition byte ranges across eligible channels.
5. **Symmetric native core:** A single Rust core compiled for desktop and Android hosts protocol framing, scheduling, transport sessions, virtual adapter bridging, and FFI exports.
6. **Transparent application compatibility:** Virtual Layer-3 adapters and user-mode Enact-As modules allow unmodified software to communicate over a private virtual subnet (`10.88.0.0/24`).
7. **Local-first cooperative pooling:** Multi-device WAN aggregation executes directly between user-owned devices via a loopback proxy without external relay infrastructure.

## 2. Layered Workspace Architecture

| Layer / Crate | Role in v1.0.0 |
| :--- | :--- |
| `fabric-proto` | Zero-copy binary wire framing, `ChannelMask` bitmask, frame variants (`MicroProbe`, `SentinelReport`, `DataBlueprint`, `DataChunkHeader`, `SackFrame`, `TunPacket`), and end-to-end `SessionCipher` frame protection. |
| `fabric-sentinel` | Auxiliary-link topology selector (`select_topology`), 3-tier strict-priority multiplexer (`SentinelMux`), and closed-loop dynamic chunk-size controller (`ChunkSizer`). |
| `fabric-scheduler` | Pre-flight micro-probe evaluation, non-overlapping range allocator (`BulkDispatcher`), single-path interactive failover controller (`InteractiveSwitcher`), and direct-offset reassembler with BLAKE3 verification. |
| `fabric-transports` | Cross-platform socket tuning, zero-allocation frame codec, resumable file sync (`.hfresume`), multi-lane physical transports, flow pinning, SWRR single-flow striping, adaptive TCP pacing, and multi-peer mesh relay. |
| `fabric-tun` | IPv4/IPv6 header inspection, traffic classification (`:19300` HID, `:19301` display), packet bundling, `VirtualTun` trait, pure-Rust dynamic Wintun loader, and `PacketGateway`. |
| `fabric-converge` | Symmetric binary framing for HID input events (`MouseMove`, `MouseButton`, `MouseWheel`, `KeyEvent`, `TouchEvent`) and display stream frames. |
| `fabric-bypass` | Structured IPC bridge supporting Enact-As compatibility workflows and transport integration. |
| `fabric-ffi` | Shared `FabricEngine` runtime exposing C-ABI and Android JNI (`com.hyperfabric.core.NativeBridge`) entry points plus non-blocking Android TUN descriptor handling and Virtual Drive hosting. |
| Desktop & Android Apps | Tauri v2 Windows shell (`hyperfabric-desktop`) and Kotlin + Jetpack Compose Android client (`MainActivity`, `PcScreenActivity`, `HyperFabricVpnService`, `LanDiscoveryReflector`, `AndroidLinkRefreshPipeline`). |

## 3. Binary Protocol and Channel Mask (`fabric-proto`)

All control and data messages share a compact binary envelope supporting encrypted transport via `SessionCipher`. When pairing is active, encryption covers frame negotiation, probes, blueprints, sentinel reports, acknowledgments, and tunnel packets with no-downgrade enforcement and mismatch rejection.

The `ChannelMask` bitmask enumerates selectable physical and wireless link classes:

* `0x01` -- USB (forwarded or tethered USB links)
* `0x02` -- Wired Ethernet
* `0x04` -- Wi-Fi Infrastructure LAN
* `0x08` -- Wi-Fi Direct / Hotspot
* `0x10` -- Cellular WAN (explicitly opt-in)
* `0x20` -- Bluetooth Classic
* `0x40` -- Bluetooth Low Energy (BLE)

## 4. Three-Tier Auxiliary Control Plane (`fabric-sentinel`)

Instead of restricting constrained channels solely to discovery, `SentinelMux` organizes auxiliary-link traffic into three strict-priority classes:

* **P0 -- Interference Sentinel:** Carries fresh channel-condition reports derived from probe timing observations and queue pressure. Stale alerts coalesce in place so receivers react only to current state.
* **P1 -- Data Blueprint:** Transmits transfer metadata--object length, offset layout, and BLAKE3 digest--before or alongside bulk delivery.
* **P2 -- Micro-Payload Harvesting:** Utilizes remaining auxiliary capacity for small non-overlapping payload slices without blocking P0 or P1 frames.

Incoming P0 reports feed `ChunkSizer`, which dynamically adjusts chunk sizing and triggers link-weight scaling, temporary pausing under severe degradation, or interactive switch recommendations, ramping back up after consecutive clean intervals (`CLEAN_INTERVALS_FOR_RAMP`).

## 5. Dual-Mode Scheduling and Direct-Offset Reassembly (`fabric-scheduler`)

* **Pre-Flight Calibration:** Sessions open with scaled micro-probes (`MicroProbe`) sized appropriately for each channel class so constrained radios are not stalled during startup.
* **Interactive Mode (`InteractiveSwitcher`):** Input, control, and display streams stay pinned to a single selected active channel and switch automatically to the next eligible path if conditions degrade or a channel disappears.
* **Bulk Mode (`BulkDispatcher`):** Bulk transfers partition payloads into strictly non-overlapping `RangeAssignment` byte intervals across enabled channels. Mid-transfer mask updates (such as disconnecting a cable or toggling Cellular) reassign unacknowledged ranges without restarting the transfer.
* **Direct-Offset Reassembly:** Receivers allocate target positions from the P1 blueprint, write out-of-order chunks directly to final offsets, return compact `SackFrame` acknowledgments, and verify final integrity via **BLAKE3**.

## 6. Transport Engine, Pacing, and Mesh Relay (`fabric-transports`)

The transport layer implements platform-aware socket configuration (`TCP_NODELAY`, `SO_KEEPALIVE`, and escalating socket-buffer sizing), stack-encoded streaming frame writes, and `read_buf` decoding. Above individual sockets, `tunnel_session` coordinates:

* **Multi-lane transport** across eligible physical channels with per-lane health tracking.
* **Flow pinning** for concurrent multi-connection traffic and **Smooth Weighted Round-Robin (SWRR)** single-flow striping encoded inside `TunPacket` sequence headers with receiver-side reordering.
* **Live control feedback** feeding `ChunkSizer` decisions and link viability gating once live samples arrive.
* **Resumable file streaming** backed by `.hfresume` checkpoint state.
* **Adaptive TCP pacing** (Sprint 7) shaping outbound transmission cadence under varying link conditions.
* **Multi-peer mesh relay** (Sprint 7) extending forwarding beyond a strictly adjacent device pair.

## 7. Virtual Layer-3 Gateway and Enact-As Mode

### 7.1 Virtual Interfaces (`fabric-tun` and `HyperFabricVpnService`)

On Windows, HyperFabric dynamically loads `wintun.dll` via pure-Rust FFI with RAII teardown, avoiding build-time MSVC import-library coupling. On Android, `HyperFabricVpnService` uses the platform `VpnService` API with a non-blocking TUN file descriptor to route local peer-to-peer traffic (`10.88.0.1 <-> 10.88.0.2`). `PacketGateway` separates IPv4/IPv6 packets into interactive traffic (including HID port `:19300` and display port `:19301`) and batched bulk bundles.

### 7.2 User-Mode Enact-As Compatibility

* **Enact-As-LAN:** Multicast DNS (`224.0.0.251:5353`) and UDP broadcast reflection across the virtual subnet enable unmodified LAN-discovery applications to detect peers across `10.88.0.x`.
* **Enact-As-USB Debugging:** User-mode ADB bridging across the virtual subnet enables standard ADB workflows and `scrcpy` sessions without OS driver test-signing mode.
* **Enact-As-Bluetooth & BLE Discovery:** Coordinates local bridging alongside compact **20-byte** base and **27-byte** extended BLE Manufacturer Specific Data beacons (`0x4846`), with bit 5 (`BLE_FLAG_HAS_SUBNET_HINT`) carrying an optional 7-byte cross-subnet IPv4, port, and CIDR prefix hint (`SubnetPeerHint`).

## 8. Convergence, Operations, and Cooperative WAN Pooling

* **Interactive Convergence (`fabric-converge`):** Binary framing for remote display updates (`:19301`) and HID events (`:19300`).
* **Bonded Virtual Drive:** WebDAV and HTTP Range file access exposed over `:19200` with optional local multi-stream proxy forwarding (`:19209`).
* **Operational Tooling:** Named connection **Profiles**, **Transfer Lock** QoS/priority controls, **Watchdog** recovery logic, and structured **Telemetry Export**.
* **Cooperative Multi-Device WAN Pooling (Sprint 8):** Helper devices run `WanExitWorker` (`:19400`) while the primary desktop runs `WanPoolAggregator` (`127.0.0.1:19480`), exposing a unified local HTTP, HTTPS `CONNECT`, and SOCKS5 proxy. The aggregator supports active health probing, **Weighted** or **Round-Robin** worker scheduling, automatic failover, parallel byte-range downloads, and a reversible backup-and-restore Windows system proxy toggle.

## 9. Release Hardening and Packaging Pipeline

v1.0.0 release artifacts are built under a hardened profile designed for minimal binary footprint, clean packaging, and verifiable distribution:

* **Rust release configuration:** `opt-level = 3`, `lto = "thin"`, `codegen-units = 1`, `strip = "symbols"` (preserving exported JNI symbols), and `panic = "unwind"` for safe FFI panic boundaries.
* **Path scrubbing:** `CARGO_ENCODED_RUSTFLAGS` applies `--remap-path-prefix` using the ASCII unit-separator delimiter so local workspace and toolchain paths are omitted from release binaries.
* **Desktop packaging:** Tauri v2 with custom multi-resolution PNG/ICO assets, disabled WebView DevTools (`devtools: false`), and an NSIS per-machine Windows installer alongside the portable binary.
* **Android hardening:** R8 full-mode minification and resource shrinking, JNI keep rules preserving `com.hyperfabric.core.NativeBridge`, stripping of `Log.v`, `Log.d`, and `Log.i` calls, and 4096-bit RSA release APK signing.
* **Integrity verification:** Published alongside `SHA256SUMS.txt` for independent checksum verification prior to installation.