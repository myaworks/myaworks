# Hi, I'm myaworks

Principal Systems & AI Architect building end-to-end systems across **real-time embedded Linux & audio DSP** (`Go`, `Rust`, `C`), **native Apple platforms** (`Swift`, `SwiftUI`), **acoustic & process-assessment tooling** (`Python`), and **zero-cost self-hosted pipelines**.

---

## Audio Systems, DSP & Acoustics

| Project | Stack | Description |
|---|---|---|
| **OnyX** (`audiophile_streaming_system`) | Go · Rust · C | Distributed real-time audiophile streaming OS and DSP engine on embedded Linux — CPU-isolated `SCHED_FIFO` ALSA `MMAP` (`PCM 768 kHz` / `Native DSD512`), physical-modeling DSP, and Ed25519-signed OTA updates *(private)* |
| **UPnPlay** | Swift · SwiftUI | Native macOS & iOS/iPadOS high-resolution UPnP/DLNA and OpenHome control point built with Apple frameworks only — zero third-party dependencies *(private)* |
| **Acoustica** | Python | Portable room & loudspeaker acoustic measurement and diagnostic suite — UMIK-1 sweep analysis, dual-vocal separation, psychoacoustic tilt, and distortion reporting *(private)* |
| **RoonScope** | Swift · SwiftUI | Native macOS LAN discovery (SOOD, mDNS, SSDP) and lossless streaming to Roon-capable network players over DLNA & BluOS — no AirPlay *(private)* |
| **upnp-scope** | JavaScript · HTML | Browser-based UPnP/DLNA LAN discovery and capability filter powered by a zero-dependency local Node SSDP bridge *(private)* |
| **LMSstatus** | Shell | Play/pause GPIO status monitor for Logitech Media Server & piCorePlayer ([public](https://github.com/myaworks/LMSstatus)) |
| **owlyaudio-site** | HTML · CSS | Web presence for [Owly Audio](https://owlyaudio.com), an independent audio software & R&D initiative *(private)* |

## Utilities, Automation & Compliance Tooling

| Project | Stack | Description |
|---|---|---|
| **PDFOCR** | Swift | Adds a searchable text layer to scanned PDFs offline using the macOS Vision framework — CLI & native app ([public](https://github.com/myaworks/PDFOCR)) |
| **homebrew-tap** | Ruby | Homebrew tap for public CLI tools — `brew install myaworks/tap/pdf-ocr` ([public](https://github.com/myaworks/homebrew-tap)) |
| **goldtv** | JavaScript · Python | 24/7 live gold & currency dashboard and TV kiosk PWA — Python fetcher on Oracle Always Free + Cloudflare Workers & D1, $0/month ([live](https://goldtv.myaworks.workers.dev)) *(private)* |
| **assessment_utility** | Python | ISO/IEC 330xx, 15504-5, 12207 & Automotive SPICE process model mapping, offline search, and assessment report pipeline *(private)* |

---

## Core Stack

`Go (CGO)` · `Rust` · `C` · `Swift 6 / SwiftUI` · `Python` · `JavaScript` · `Embedded Linux (ALSA / systemd)` · `SQLite (WAL / FTS5)` · `Cloudflare Workers & D1`

## Links

- [LinkedIn](https://www.linkedin.com/in/tcetin/)
- [Owly Audio](https://owlyaudio.com)
