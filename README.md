# FileBoundary

Recovers files locked by enterprise transparent-encryption DLP (minifilter drivers). It identifies which files are encrypted, decrypts them offline with your own key material, and verifies every restored file byte for byte. Local-first, with a native desktop interface and an agent-friendly CLI.

[Releases](https://github.com/turlamai-labs/fileboundary/releases) · [Windows CI](https://github.com/turlamai-labs/fileboundary/actions/workflows/windows-core.yml) · Windows 10/11 x64

**English** · [简体中文](README.zh-CN.md)

## Start here

[User guide](docs/USER-GUIDE.md) · [中文使用指南](docs/USER-GUIDE.zh-CN.md)

Use only on systems you own and administer. Preserve original files. Recognising a file signature, or copying a file out through the encrypting application, is not proof of recovery; only a byte-for-byte match against a known-good original counts.

## Features

- Read-only inventory that tells you which files are encrypted and by which filter driver.
- Windows filter-driver diagnostics, with explicit incomplete and permission-limited results.
- Offline decryption with your key material (pad file), writing plaintext to a directory you choose.
- Byte-for-byte verification of each restored file against a known-good original, with an evidence report.
- Versioned JSON CLI and a local Windows GUI.
- Release checking and signed update infrastructure; see the documented release status.

## Install

The MSI is the primary installer and ships with every tagged release, alongside a portable zip and the source archive; checksums are in `SHA256SUMS.txt`. Download the latest MSI from the [product page](https://fileboundary.jrtx.site/), which serves installers through `dl.jrtx.site`; [GitHub Releases](https://github.com/turlamai-labs/fileboundary/releases) is the fallback and carries the release notes and `SHA256SUMS.txt`. The CLI is source-run for now. The MSI carries no Authenticode signature yet, so Windows SmartScreen warns on first run; check the download against `SHA256SUMS.txt` before running it. See [Windows QA](docs/windows-qa.md) and [release policy](docs/decisions/ADR-0010-windows-msi-install-face.md).

## Command line for agents

The engine's core use cases are callable without the desktop window. Run the CLI from a source checkout with Racket CS 9.3; it prints one JSON document and uses exit code `0` for success, `1` for a partial result, `2` for a usage error and `3` for a runtime error. The full contract is in [docs/cli-contract.md](docs/cli-contract.md).

```bash
racket src/cli.rkt version
racket src/cli.rkt scan "C:\Encrypted" --max-files 500
racket src/cli.rkt doctor
racket src/cli.rkt verify --original "C:\Encrypted\document.pdf" --exported "D:\ApprovedExports\document.pdf"
racket src/cli.rkt decrypt --in "C:\Encrypted\doc.docx" --out "D:\Recovered\doc.docx" --pad D:\keys\pad.json
```

The installer and portable package ship the desktop host only; the CLI is not yet packaged as an executable.

## Product design

[Design specification](design/DESIGN.md) · [Prototype source](design/index.html) · [Website source](site/index.html)

The browser prototype uses synthetic data and never runs the native engine.

## Architecture

A Racket engine shared by the CLI and the Rivet / WinUI 3 desktop host. See [architecture](docs/architecture.md), [CLI contract](docs/cli-contract.md) and [GUI development](docs/gui-development.md).

## Documentation

[Security](docs/security.md) · [Authorized recovery](docs/authorized-recovery.md) · [Testing](docs/testing.md) · [Development](docs/development.md) · [Decisions](docs/decisions/) · [Historical release and engineering notes](docs/product-history.md)

## Development

Read [AGENTS.md](AGENTS.md). Changes go through PRs and CI; interactive Windows acceptance is a separate release gate.

## License

Proprietary. Free for personal use on machines you own and administer. Decryption uses key material you supply. Redistribution, resale and commercial use require written permission. No source licence is granted.
