# HyperFabric (v1.0.0)

**Cross-Platform Multi-Link Communication Gateway & Cooperative WAN Pool**

HyperFabric combines multiple physical and wireless network links between devices behind a unified software transport core, presents a transparent Layer-3 virtual network interface to unmodified applications, and enables cooperative peer-to-peer WAN proxy pooling with zero cloud relays.

> **Interactive Visual Guide:** Open [`docs/comic-guide.html`](docs/comic-guide.html) for the illustrated guide: *HyperFabric -- How Many Roads Become One*.
> **Architecture Paper:** Read [`docs/architecture-paper.md`](docs/architecture-paper.md) or compile [`docs/architecture-paper.tex`](docs/architecture-paper.tex) for the full technical description.

---

## Downloads (Free -- Release v1.0.0)

| Platform | File | Package Size | SHA-256 |
| :--- | :--- | :---: | :--- |
| **Windows x64 Installer** | [`HyperFabric_1.0.0_x64-setup.exe`](https://github.com/space-tunnel/hyperfabric-releases/releases/download/v1.0.0/HyperFabric_1.0.0_x64-setup.exe) | 2.67 MB | `1355af26a11adf8f6f4fec96fe9785caba2c75cdb103e76249cd381cc8421281` |
| **Windows x64 Portable** | [`HyperFabric-1.0.0-win64-portable.exe`](https://github.com/space-tunnel/hyperfabric-releases/releases/download/v1.0.0/HyperFabric-1.0.0-win64-portable.exe) | 8.96 MB | `c6048fc09bc0ba93ceac566f4f3712c6318e45bbb4ebdc7ac601ed64b15f917e` |
| **Android (arm64-v8a)** | [`HyperFabric-1.0.0-arm64-release.apk`](https://github.com/space-tunnel/hyperfabric-releases/releases/download/v1.0.0/HyperFabric-1.0.0-arm64-release.apk) | 3.16 MB | `00d8390c929f06374e2227a98167c5e39327a1f306c18ea2906f776edb7d8c6e` |

Verify checksums before installing:

```powershell
# Windows PowerShell
Get-FileHash -Algorithm SHA256 .\HyperFabric_1.0.0_x64-setup.exe
Get-FileHash -Algorithm SHA256 .\HyperFabric-1.0.0-win64-portable.exe
Get-FileHash -Algorithm SHA256 .\HyperFabric-1.0.0-arm64-release.apk
```

```bash
# Linux / macOS / Termux
sha256sum -c SHA256SUMS.txt
```

---

## What Technology Is Inside

* **Zero-Copy Binary Wire Protocol (`fabric-proto`):** Compact framing with a live selectable `ChannelMask` bitmask covering USB, Wired Ethernet, Wi-Fi Infrastructure LAN, Wi-Fi Direct / Hotspot, optional Cellular WAN, Bluetooth Classic, and BLE. Includes end-to-end encrypted framing (`SessionCipher`) with pairing-key enforcement and no-downgrade handling.
* **Three-Tier Auxiliary Control Plane (`fabric-sentinel`):** Assigns the most constrained active link a strict-priority queue: **P0** Interference Sentinel, **P1** Data Blueprint metadata (sizes, byte offsets, BLAKE3 digest), and **P2** opportunistic micro-payload harvesting. Drives closed-loop dynamic payload chunk sizing.
* **Dual-Mode Scheduling & Reassembly (`fabric-scheduler`):** Pre-flight micro-probe calibration, switching-first pinning for interactive traffic (`InteractiveSwitcher`), strictly non-overlapping byte-range striping for bulk payloads (`BulkDispatcher`), Selective Acknowledgments (`SACK`), direct-offset out-of-order reassembly, and BLAKE3 integrity verification.
* **Adaptive Transport Engine (`fabric-transports`):** Cross-platform socket tuning, zero-allocation streaming frame codec, resumable file checkpoints (`.hfresume`), multi-lane physical transports, flow pinning, Smooth Weighted Round-Robin single-flow striping with sequence reordering, live probe-driven state tracking, adaptive TCP pacing, and multi-peer mesh relay support.
* **Layer-3 Virtual Gateway (`fabric-tun` & Android `VpnService`):** Pure-Rust dynamic Wintun adapter loader on Windows paired with Android `VpnService` (`10.88.0.1 <-> 10.88.0.2`), routing IPv4/IPv6 packets classified into interactive and bulk classes so unmodified third-party software traverses the multi-link fabric.
* **Enact-As Mode:**
  * **Enact-As-LAN:** Multicast DNS (`224.0.0.251:5353`) and UDP broadcast reflection across the virtual subnet.
  * **Enact-As-USB Debugging:** User-mode ADB over the virtual tunnel and optional `scrcpy` integration.
  * **Enact-As-Bluetooth & BLE Discovery:** Local bridge coordination paired with compact 20-byte base and 27-byte extended BLE manufacturer beacons (`0x4846`) carrying optional cross-subnet peer hints.
* **Convergence & Operations (`fabric-converge`, `fabric-bypass`, Desktop & Android UI):** Remote display stream (`:19301`) and HID input channel (`:19300`), WebDAV + HTTP Range virtual drive (`:19200`), saved connection profiles, Transfer Lock QoS controls, Watchdog recovery, structured telemetry recorder, and shared native FFI core (`fabric-ffi`) consumed by Tauri v2 (Windows) and Kotlin + Jetpack Compose (Android).
* **Cooperative Multi-Device WAN Pooling:** Helper devices expose `WanExitWorker` (`:19400`) while the primary desktop runs `WanPoolAggregator` (`127.0.0.1:19480`) providing a unified local HTTP, HTTPS `CONNECT`, and SOCKS5 proxy with health probing, Weighted or Round-Robin selection, automatic failover, parallel byte-range downloads, and backup-and-restore Windows proxy switching.
* **Release Hardening:** Compiled with Rust 2024 release optimizations (`opt-level = 3`, thin LTO, single codegen unit, symbol stripping), build-path prefix scrubbing, disabled WebView DevTools, Android R8 full-mode minification and resource shrinking, verbose/debug log stripping, and 4096-bit RSA APK signing.

---

## First-Install Guide (Free Distribution Notes)

* **Windows SmartScreen:** Because v1.0.0 is distributed free without a paid EV certificate, Windows may show an unrecognized publisher dialog on first launch. Verify the SHA-256 hash above, then select **More info -> Run anyway**. Run HyperFabric as Administrator when enabling the Wintun Layer-3 virtual tunnel.
* **Android Sideloading:** Allow **Install unknown apps** for your browser or file manager after confirming the APK SHA-256 hash. Android `VpnService` runs strictly locally for peer-to-peer device linking (`10.88.0.0/24`) with no remote data collection.
* **Free Automatic Android Updates (Obtainium):** Install [Obtainium](https://github.com/ImranR98/Obtainium) and add this repository's public Releases URL to check and install future APK releases directly.

---

## Distribution & Licensing Notice

Compiled release binaries are provided free of charge for end-user use. Source code is maintained separately and is not part of this public release repository.