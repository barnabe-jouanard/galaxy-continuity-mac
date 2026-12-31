<p align="center"><img src="docs/images/home-dashboard.png" width="820" alt="Galaxy Continuity One UI Home Dashboard"></p>

<h1 align="center">Galaxy Continuity for macOS</h1>

<p align="center">The Samsung Galaxy Book connected ecosystem natively on macOS in Swift &amp; SwiftUI.<br>Speaks Samsung's BLE, RFCOMM, LAN, and IMS protocols directly — no Windows relay or Android helper required.</p>

<p align="center">
  <a href="https://github.com/barnabe-jouanard/galaxy-continuity-mac/releases"><img src="https://img.shields.io/badge/release-v1.2--beta.2-1472FF" alt="Release v1.2-beta.2"></a>
  <img src="https://img.shields.io/badge/platform-macOS%2013%2B-000000?logo=apple" alt="macOS 13+">
  <img src="https://img.shields.io/badge/swift-6.0%2B-F05138?logo=swift" alt="Swift 6.0+">
  <a href="docs/V1_1.md"><img src="https://img.shields.io/badge/tests-136%20passing-00C471" alt="136 tests passing"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license"></a>
  <a href="https://buymeacoffee.com/clascheur" rel="nofollow"><img src="https://img.shields.io/badge/Buy_Me_A_Coffee-clascheur-ffdd00?logo=buymeacoffee&amp;logoColor=000" alt="Buy Me A Coffee"></a>
</p>

<p align="center"><a href="#what-it-does">Features</a> · <a href="#interface-preview">Screenshots</a> · <a href="#get-started">Get started</a> · <a href="#how-it-works">How it works</a> · <a href="#build-from-source">Build</a> · <a href="#known-limitations">Limitations</a> · <a href="#license">License</a></p>

> **Disclaimer:** Interface images are synthetic demos, not live account captures. Core clipboard and hotspot features require no Android helper. Nearby clipboard/image transfer is separate from Samsung Internet calling; an overseas native tablet CMC call was owner-confirmed, which does not establish cloud clipboard support or overseas Mac audio.

> **Current preview (`v1.2-beta.2`):** Updates the packaged in-app updater to `barnabe-jouanard/galaxy-continuity-mac`, adds auto-refresh for expired account keys, and fixes the sidebar unfold animation. See [v1.1 release notes](docs/V1_1.md), [v1.0 release notes](docs/V1_0.md), and [privacy review](docs/PRIVACY_REVIEW.md).

## What it does

- **Auto-connect to nearby Galaxy devices** on launch, passive BLE detection, Mac wake, and Wi-Fi changes with exponential backoff.
- **Enroll natively via Samsung Account** (`ASWebAuthenticationSession` + PKCE) with an independent RSA-2048 PKCS#10 certificate (`KC01`).
- **Sync clipboard text, HTML, and images** bidirectionally between Galaxy phones, tablets, Galaxy Books, and your Mac.
- **Place and answer cellular calls via Samsung CMC** (`SIP/TLS`, `AMR-WB 16 kHz`, `SDES SRTP` with echo cancellation), plus optional SIP-disabled `Phone.app` bridging.
- **Auto-switch Galaxy Buds** over Samsung TWU RFCOMM (`0xFC..0xCC`) when macOS audio playback starts.
- **Mount Galaxy phone storage wirelessly** in Finder (`/Volumes/media`) via MCF SDK AppId `10` and per-session SMB credentials.
- **Share your Mac mouse, trackpad, and keyboard** with Multi Control (6 ms UDP pointer pipeline, DSCP CS6, `WheelPacer`, and screen-edge crossing).
- **Trigger Auto Hotspot & Apple Batteries widget** over authenticated MCF channels and IOKit accessory power sources (macOS 14+).

## Interface Preview

| Phone Calls (Samsung CMC) | Galaxy Buds Auto Switch | Nearby Devices |
|---|---|---|
| ![Phone Calls](docs/images/phone-calls.png) | ![Galaxy Buds](docs/images/galaxy-buds.png) | ![Nearby Devices](docs/images/nearby-devices.png) |

## Feature & Protocol Overview

| Capability | Protocol / Transport | Key Implementation Files |
|---|---|---|
| **Account & CSR Enrollment** | OAuth PKCE (`boz0m1awhe`) + RSA-2048 PKCS#10 CSR (`KC01`) | `NativeSignIn.swift`, `Enrollment.swift`, `ProfileStore.swift` |
| **BLE & Bonjour Discovery** | BLE `75 00 02 18` SHA-256 XOR + L2CAP CoC (PSM `128`) + `_mcfds._tcp` | `BluetoothDiscovery.swift`, `BluetoothChannel.swift`, `Discovery.swift` |
| **MCF Handshake & Framing** | 3-message AES-GCM + P-256 ECDH → AES-256-CBC `CommandPacket` | `Authentication.swift`, `Transport.swift`, `Wire.swift` |
| **Clipboard Sync** | Handler `2` (`Command 4` gzip JSON) + AppId `102` `ProtoData` | `ClipboardSession.swift`, `ClipboardTransfer.swift`, `LANPresence.swift` |
| **Auto Hotspot** | Handler `6` / AppId `4` (`AutoHotspotMDE`) + CoreWLAN | `Hotspot.swift`, `WiFiMenuHotspot.swift`, `GalaxyContinuityWiFiMenuHook.m` |
| **Apple Batteries Widget** | IOKit `Accessory Source` power source publication | `GalaxyBatteryPublisher.swift`, `DeviceBatteryBadge.swift` |
| **Phone Calls (CMC)** | ACS/Entitlement + `pc_` lease + SIP/TLS + AMR-WB + SDES SRTP | `CallingAccount.swift`, `CallingMediaSession.swift`, `PhoneAppBridge.swift` |
| **Galaxy Buds Auto Switch** | IOBluetooth RFCOMM TWU (`0xFC..0xCC`, CRC-16/XMODEM) | `BudsProtocol.swift`, `BudsConnection.swift`, `BudsAudio.swift` |
| **Storage Share** | MCF SDK AppId `10` + `NetFS` + scoped SMB 2 lease | `FeatureSession.swift`, `StorageShare.swift`, `SMBCompatibility.swift` |
| **Multi Control** | MCF SDK AppId `1` + 6 ms UDP/TCP binary `M`/`W`/`C`/`K` | `MultiControl.swift`, `PointerPipeline.swift`, `PointerPacer.swift` |

## Get started

1. Download the latest macOS Apple Silicon archive from [GitHub Releases](https://github.com/barnabe-jouanard/galaxy-continuity-mac/releases).
2. Extract `Galaxy Continuity Lab.app`, move it to `/Applications/`, and open it.
3. Sign in with your Samsung Account directly inside the app to enroll this Mac and fetch nearby Galaxy devices.
4. Pick **Stable** (`main`) or **Preview** (`preview`) under **Settings → App Updates**. Checks are manual or optional once daily; public downloads require no GitHub token and verify SHA-256, archive bounds, and code signature.

## How it works

```mermaid
flowchart LR
  A["BLE / Bonjour (_mcfds._tcp)"] --> B["MCF Auth (P-256 ECDH + AES)"]
  B --> C["Clipboard / Hotspot / Storage"]
  B --> D["Multi Control (UDP/TCP)"]
  E["Samsung Account (OAuth + CSR)"] --> F["CMC Calling (SIP/TLS + SRTP)"]
```

## Build from source

Requires **macOS 13.0+**, **Xcode Command Line Tools** (`xcode-select --install`), and **Python 3** (for `scripts/bootstrap-calling.py`, which downloads and SHA-256 verifies `libsrtp 2.6.0`, `opencore-amr 0.1.6`, and `vo-amrwbenc 0.1.3`).

```bash
git clone https://github.com/barnabe-jouanard/galaxy-continuity-mac.git
cd galaxy-continuity-mac

# Bootstrap calling C libraries, run tests, and build the signed app
bash scripts/build-macos.sh

# Install and launch
cp -R "dist/Galaxy Continuity Lab.app" /Applications/
open "/Applications/Galaxy Continuity Lab.app"
```

For air-gapped builds where `vendor/calling-sources/*.tar.gz` are already present:

```bash
bash scripts/build-offline-macos.sh
```

Diagnostics CLI (`dist/continuity`):

```bash
./dist/continuity --version            # print version
./dist/continuity discover 8           # Bonjour _mcfds._tcp scan
./dist/continuity ble-scan 8           # Samsung BLE continuity scan
./dist/continuity ble-auth             # authenticate over BLE L2CAP
./dist/continuity hotspot              # request Auto Hotspot status
./dist/continuity buds                 # list paired Galaxy Buds
./dist/continuity cmc-check            # verify CMC calling account
```

| Read more | Purpose |
| :--- | :--- |
| [docs/README.md](docs/README.md) | Reverse engineering & architecture hub |
| [docs/V1_1.md](docs/V1_1.md) | v1.1 release notes and validation |
| [docs/BETA_3.md](docs/BETA_3.md) | Multi-device clipboard acceptance notes |
| [docs/research/battery-widget.md](docs/research/battery-widget.md) | Native Apple Batteries widget notes |
| [docs/research/auto-hotspot.md](docs/research/auto-hotspot.md) | Auto Hotspot & Wi-Fi menu research |
| [ROADMAP.md](ROADMAP.md) | Open milestones and planned extensions |

## Known limitations

- **Clipboard sync is local-proximity only:** not a cloud broadcast or Internet relay; discovery and account auth remain required.
- **Multi Control edge switching:** multi-monitor setups and long sleep/wake cycles still need broader testing (`Escape` always releases input).
- **Optional SIP-disabled hooks:** native `Phone.app` call bridging and native Wi-Fi menu Personal Hotspot entries require SIP disabled.
- **Legacy GitHub update tokens:** a successful anonymous update check deletes any token saved by a previous private build; revoking it on GitHub remains a separate account action.

## License

Released under the [MIT License](LICENSE). See [docs/THIRD_PARTY_NOTICES.md](docs/THIRD_PARTY_NOTICES.md) for third-party library licenses.
