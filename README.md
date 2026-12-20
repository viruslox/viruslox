<div align="center">
  <a href="https://www.viruslox.it">
    <img src="./profile-banner.png" alt="VirusLox — IT Infrastructure Engineer" width="100%">
  </a>

  <br><br>

  <a href="https://www.viruslox.it"><img src="https://img.shields.io/badge/WEBSITE-www.viruslox.it-a448c7?style=for-the-badge&labelColor=1f0a27" alt="Website"></a>
  <a href="https://www.viruslox.it/vlx-stream-flow"><img src="https://img.shields.io/badge/BROADCAST_STACK-VLX_Stream_Flow-a448c7?style=for-the-badge&labelColor=1f0a27" alt="VLX Stream Flow"></a>
  <a href="https://www.viruslox.it/swissknife"><img src="https://img.shields.io/badge/OPS_SUITE-VLX_SwissKnife-a448c7?style=for-the-badge&labelColor=1f0a27" alt="VLX SwissKnife"></a>
  <a href="https://lootrecycle.com/"><img src="https://img.shields.io/badge/MARKETPLACE-LootRecycle-a448c7?style=for-the-badge&labelColor=1f0a27" alt="LootRecycle"></a>
  <a href="https://discord.com/invite/keA8ZWtgnz"><img src="https://img.shields.io/badge/DISCORD-Community-a448c7?style=for-the-badge&logo=discord&logoColor=white&labelColor=1f0a27" alt="Discord"></a>
  <a href="https://www.twitch.tv/viruslox"><img src="https://img.shields.io/badge/TWITCH-viruslox-a448c7?style=for-the-badge&logo=twitch&logoColor=white&labelColor=1f0a27" alt="Twitch"></a>
  <a href="https://www.youtube.com/@viruslox"><img src="https://img.shields.io/badge/YOUTUBE-@viruslox-a448c7?style=for-the-badge&logo=youtube&logoColor=white&labelColor=1f0a27" alt="YouTube"></a>
  <a href="https://x.com/viruslox"><img src="https://img.shields.io/badge/X-@viruslox-a448c7?style=for-the-badge&logo=x&logoColor=white&labelColor=1f0a27" alt="X"></a>
</div>

---

> *"IT professional, motorhead & gamer: From mission-critical operating systems to developing backend tools for streaming, telemetry, and infrastructure automation."*

---

### `// VLX Stream Flow` — 4-Module Self-Hosted Broadcast & Telemetry Stack

Modular **Go & Linux** ecosystem taking live video, audio, and GPS telemetry from field hardware to streaming platforms or private monitoring centers ([architecture blueprint →](https://www.viruslox.it/vlx-stream-flow)). All four services share a unified Go **`./deploy`** installer, updater, and **`doctor`** (`amd64`/`arm64`) with atomic `0600`/`0750` config permissions and `systemd` hardening:

| Module | Repository | Role & Architecture |
| :--- | :--- | :--- |
| **Module 01 • Edge & Transport** | [**`VLX_FrameFlow`**](https://github.com/viruslox/VLX_FrameFlow) | Multi-binary Go suite (`client`, `server`, embedded Svelte `vlx_frontend`) turning **Rockchip RK3588** SBCs (Orange Pi 5 Plus, Radxa Rock 5T) + a VPS relay into a dual-protocol bonding unit (**MLVPN** UDP + **MPTCP/Shadowsocks** TCP), multi-camera **SRT** encoder, `gpsd` OsmAnd sender, and `peers.yaml` fleet source. |
| **Module 02 • GPS & Telemetry** | [**`VLX_PathFlow`**](https://github.com/viruslox/VLX_PathFlow) | Private-first Go geospatial server + embedded **Svelte 5** ops GUI with pure-Go `systemd` sandboxing: ingests **OsmAnd / Traccar** & **OwnTracks** from FrameFlow units (`peers.yaml` fleet sync) and Android/iOS phones, enforces server-side privacy exclusion zones, exposes Control API (`:8780`) for emergency stealth, and serves toggleable **Telemetry HUD & Live Map** overlays. |
| **Module 03 • Composition** | [**`VLX_VisionBridge`**](https://github.com/viruslox/VLX_VisionBridge) | *"Headless OBS"* in Go for remote 24/7 Linux VMs: **DOM-dominant** Chromium compositor across up to **13 Z-layers (`Z0`–`Z12`)** (WebRTC/WHEP camera ingest + live overlays, Chromium crash auto-restart) captured by static passive **GStreamer** (`ximagesrc` on Xvfb `:99` + `pulsesrc`) into local **MediaMTX** (RTMPS/TLS egress), controlled via IPC Unix socket. |
| **Module 04 • Control & Audio** | [**`VLX_ChatBridge`**](https://github.com/viruslox/VLX_ChatBridge) | Single-binary Go command router with **6 hot-swappable modules** (`ChatFlow`, `AudioBridge`, `Server`, `Streaming`, `AudioSource`, `Connector`): **Twitch & YouTube** live events, self-hosted browser overlays/alerts, bi-directional **Discord Voice ↔ SRT**, and unified ecosystem routing (IPC → VisionBridge, HTTP relay → FrameFlow, webhooks → PathFlow). |

---

### `// VLX SwissKnife` (`VLX_SwissTools`) — Zero-Root User-Space Ops & Creative Shell

Production-hardened **Zero-Root User-Space** Bash suite — all configs & secrets strictly isolated in `~/.VLX_SwissTools/` (`0600`/`0700`, decoupled from Git), fail-closed permission checks, `flock` concurrency locking, `--dry-run` safety, atomic staging, and `git pull --ff-only` self-updates ([full suite overview →](https://www.viruslox.it/swissknife)):

| Project | Stack | Description |
| :--- | :--- | :--- |
| [**`PKI_SwissKnife`**](https://github.com/viruslox/PKI_SwissKnife) | `Bash` • `OpenSSL` | End-to-end Private CA & TLS/mTLS lifecycle: Root/Intermediate CAs (renew/rekey, `pathlen`), Server/Client/Dual SAN certs (DNS/IPv4/IPv6), External CA CSR & signed import, RFC 8446 fullchains, `0600` PKCS#12, inventory & CRL revocation. |
| [**`MariaDB_SwissKnife`**](https://github.com/viruslox/MariaDB_SwissKnife) | `Bash` • `MariaDB/MySQL` | Zero-root DBA automation: isolated `0600` `--defaults-file`, `--single-transaction` gzip backups + retention, missing-PK & conditional `OPTIMIZE`, MariaDB 10.4+/MySQL 8+ `--strict` security audits, and validated bulk `InnoDB` migrations. |
| [**`pgSQL_SwissKnife`**](https://github.com/viruslox/pgSQL_SwissKnife) | `Bash` • `PostgreSQL` | Multi-profile local (`initdb`) & remote PostgreSQL ops: `systemd --user` timers, parallel `pg_dump` + cluster globals + retention, `VACUUM ANALYZE`, live Cache Hit Ratio & slow query monitor, and read-only `pg_hba.conf`/SSL security audits. |
| [**`Acid_Shell`**](https://github.com/viruslox/Acid_Shell) | `Bash` • `GCC / FFmpeg` | Algorithmic audiovisual lab: **`Acid_Video.sh`** (10 mathematical/chaotic visual generators + stackable modifiers + SRT/RTSP/RTMP/UDP live streaming) & **`Acid_Audio.sh`** (GCC-compiled bytebeat 8-bit DnB live mixer with atomic FIFO hot-swap & crash recovery). |

---

### `// Gaming, Sim Racing & Digital Platforms`

- **[LootRecycle (`lootrecycle.com`)](https://lootrecycle.com/)** — *Two-Sided, Vendor-Blind Steam Key Marketplace* ([full details →](https://www.viruslox.it/lootrecycle)):
  - **Buy Verified Keys (30%–70% Off):** Exact titles, included DLCs, and direct Steam links up front, zero blind mystery boxes, instant delivery, PayPal/card checkout, 48h replacement guarantee, and Steam Wishlist stock alerts.
  - **[Sell Keys · Partner Program (`0% Launch Fee`)](https://lootrecycle.com/partner):** Turn surplus Steam keys into cash with **0% platform fee** during launch, Fair FIFO Buy Box, manual or auto-pricing, single/CSV batch upload, `€0.00` key gifting, and payouts from `€10.00` via PayPal or SEPA.
- **VirusModLox v0.20 (`1,080+ Subscribers`)** — Official high-speed convoy powertrain (`VirusGearLox` 1,235–6,400 HP engines, 6/7-speed transmissions, 5 air horns) + new **neon AWD chassis** across all vanilla trucks:
  - [**Steam Workshop — Euro Truck Simulator 2 (`id=3284117259`)**](https://steamcommunity.com/sharedfiles/filedetails/?id=3284117259) — *6x6 VirusRacing AWD (all 23 trucks)* • Server: `ets2.viruslox.it`
  - [**Steam Workshop — American Truck Simulator (`id=3620907258`)**](https://steamcommunity.com/sharedfiles/filedetails/?id=3620907258) — *8x8 / 6x6 VirusSport AWD (all 17 trucks)* • Server: `ats.viruslox.it`
- **BeamNG.Drive (BeamMP)** — Multiplayer physics & motorhead server: `beammp.viruslox.it`

---

<div align="center">
  <sub><strong><a href="https://www.viruslox.it">www.viruslox.it</a></strong> — Online since September 21, 2004 • CopyLeft viruslox | Powered by Linux, OpenSource &amp; Caffè.</sub>
</div>
