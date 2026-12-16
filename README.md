# Setup Blyx

[![CI](https://github.com/Rahulchaube1/setup-blyx/actions/workflows/ci.yml/badge.svg)](https://github.com/Rahulchaube1/setup-blyx/actions/workflows/ci.yml)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](LICENSE-MIT)

Official GitHub Action to download, SHA-256 verify, and install the [Blyx](https://www.blyx-lang.space/) (`.blyx`) compiler toolchain (`blyx`, `blyxc`) on GitHub Actions runners.

## Quickstart

```yaml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Blyx
        uses: Rahulchaube1/setup-blyx@v1
        with:
          version: v0.6.0

      - name: Check, run, and test
        run: |
          blyx --version
          blyx fmt --check
          blyx check
          blyx test
```

### Multi-OS Matrix (Linux, macOS, Windows)

```yaml
jobs:
  verify:
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: Rahulchaube1/setup-blyx@v1
        with:
          version: v0.6.0
      - run: blyx --version
```

### Installing a Nightly Release

```yaml
- uses: Rahulchaube1/setup-blyx@v1
  with:
    version: nightly-2026-12-09
```

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `version` | No | `v0.6.0` | Published Blyx release tag to install (for example: `v0.6.0` or `nightly-2026-12-09`). |
| `repository` | No | `Rahulchaube1/blyxxxx` | GitHub repository hosting the official Blyx release archives and `SHA256SUMS`. |

## Outputs

| Output | Description |
| --- | --- |
| `version` | Installed Blyx release tag. |
| `install-dir` | Absolute path to the installed Blyx toolchain directory added to `PATH`. |

## Supported Runners

| OS | Architecture | Archive |
| --- | --- | --- |
| Linux | `x86_64` | `blyx-<version>-x86_64-unknown-linux-gnu.tar.gz` |
| Linux | `arm64` | `blyx-<version>-aarch64-unknown-linux-gnu.tar.gz` |
| macOS | `x86_64` | `blyx-<version>-x86_64-apple-darwin.tar.gz` |
| macOS | `arm64` | `blyx-<version>-aarch64-apple-darwin.tar.gz` |
| Windows | `x86_64` | `blyx-<version>-x86_64-pc-windows-msvc.zip` |

## Security & Verification

Every download is verified against the release's published `SHA256SUMS` manifest before extraction. Installation aborts immediately if the checksum does not match.

## Links

- **Blyx Repository:** [Rahulchaube1/blyxxxx](https://github.com/Rahulchaube1/blyxxxx)
- **Starter Template:** [Rahulchaube1/blyx-starter](https://github.com/Rahulchaube1/blyx-starter)
- **Language Guide:** [doc.blyx-lang.space](https://doc.blyx-lang.space/)
- **Browser Playground:** [www.blyx-lang.space/play](https://www.blyx-lang.space/play)

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
