<div align="center">
  <h1><img src="https://raw.githubusercontent.com/mudcast/mudcast/main/assets/mudcast-wordmark.svg" alt="MUDcast" width="324" height="84" /></h1>
  <p><strong>Open, modern live streaming, instant clips, and live discovery for MUDs.</strong></p>
</div>

MUDcast lets players and MUDs broadcast crisp, selectable UTF-8 ANSI text alongside optional structured GMCP state (vitals, room, map) and AI agent decision traces — at a fraction of the bandwidth of video, with server-enforced anti-sniping delay, instant panic blackout, and WCAG-first screen-reader accessibility.

> **Status:** MCSP v0.2 developer preview / release candidate. Everything currently lives in the [`mudcast/mudcast`](https://github.com/mudcast/mudcast) monorepo while the protocol is pre-v1.0.

### What’s in [`mudcast/mudcast`](https://github.com/mudcast/mudcast)

| Area | Summary | License |
|---|---|---|
| **Open Protocol (`MCSP`, `.mcast`, `GMCP MUDcast 1`)** | Vendor-neutral wire format, replay format, and Ed25519 MUD attestation ([spec](https://github.com/mudcast/mudcast/blob/main/docs/spec/MCSP-v0.2.md)) | CC0-1.0 |
| **SDKs & Web Components** | Go SDK (`sdk/go`), zero-build `@mudcast/core` & `<mudcast-player>` ESM packages | Apache-2.0 |
| **Self-Hostable Hub & Web App** | Single-binary Go streaming server (`cmd/mudcast-server`), universal Telnet proxy (`cmd/mudcast`), and web viewer | Apache-2.0 |
| **Client Integrations** | Pure-Lua Mudlet package and screen-reader-friendly TinTin++ script | Apache-2.0 |

### Core Principles

- **Protocol Independence:** The spec is public domain (CC0-1.0). Anyone can run a self-hosted hub, competing directory, or standalone viewer.
- **Anti-Sniping & Privacy:** One server-enforced publication timeline (`t_pub`), instant `##panic` delay-ring purge, and RFC 8628 device pairing (zero credentials over Telnet).
- **Accessibility Is Founding:** Real selectable UTF-8 DOM text (never canvas-only), controlled screen-reader live-region pacing (`Alt+P` / `Alt+C`), spoken GMCP status (`Alt+V` / `Alt+R`), and WCAG AAA High Contrast.

### Get Involved

- Explore the codebase & run a local hub: [`mudcast/mudcast`](https://github.com/mudcast/mudcast)
- Good first tasks & RFC process: [`CONTRIBUTING.md`](https://github.com/mudcast/mudcast/blob/main/CONTRIBUTING.md)
- Milestone priorities: [`ROADMAP.md`](https://github.com/mudcast/mudcast/blob/main/ROADMAP.md)

---

If you like this project, please consider donating to [withmorehope.org](https://withmorehope.org).
