# TorrentMax

[![Latest release](https://img.shields.io/github/v/release/wak29/TorrentMax)](https://github.com/wak29/TorrentMax/releases/latest)
[![Verify release](https://github.com/wak29/TorrentMax/actions/workflows/verify-release.yml/badge.svg)](https://github.com/wak29/TorrentMax/actions/workflows/verify-release.yml)

TorrentMax is a fast, ad-free BitTorrent client for Windows, built by [Systomax Technologies](https://systomax.com).

## Screenshots

<p align="center">
  <img src="docs/screenshots/dashboard.png" alt="TorrentMax dashboard with downloads and transfer stats" width="49%">
  <img src="docs/screenshots/add-torrent.png" alt="Adding a magnet link in TorrentMax" width="49%">
</p>
<p align="center">
  <img src="docs/screenshots/player.png" alt="TorrentMax built-in media player" width="49%">
  <img src="docs/screenshots/settings.png" alt="TorrentMax connection settings" width="49%">
</p>

## Download

Get the latest Windows build from the [Releases page](https://github.com/wak29/TorrentMax/releases/latest).

- `TorrentMax-Setup-3.0.10.exe` - Windows installer (x64, per-user)
- `TorrentMax-Portable-3.0.10.exe` - portable build (x64)

## Verify your download

Download `SHA256SUMS.txt` from the same release and verify in PowerShell:

```powershell
Get-FileHash .\TorrentMax-Setup-3.0.10.exe -Algorithm SHA256
```

The output must match the hash in `SHA256SUMS.txt`.

## Installation

1. Download `TorrentMax-Setup-3.0.10.exe`.
2. Run the installer on Windows 10/11 x64.
3. Silent install: `TorrentMax-Setup-3.0.10.exe /S`.

The portable build needs no installation.

## Features

- Fast BitTorrent downloads at Full Speed no artificial throttle
- Clean, focused interface with dark mode
- No ads
- Remote access
- RSS feeds
- Built-in media player
- Magnet and `.torrent` support

## Support

- Bugs and feature requests: [Issues](https://github.com/wak29/TorrentMax/issues)
- Website: https://torrentmax.us.ci

## Security

TorrentMax is proprietary software. Official binaries are published only on this repository's Releases page and on https://torrentmax.us.ci. Verify the SHA-256 checksum before running any download.

See [SECURITY.md](SECURITY.md) for vulnerability reporting.

## License

TorrentMax is proprietary software. All rights reserved. This repository hosts release binaries, documentation, and the issue tracker only; it does not grant a license to the source code.

---

Built by [Systomax Technologies](https://systomax.com).
