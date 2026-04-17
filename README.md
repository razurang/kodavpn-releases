# KodaVPN — Desktop CLI Beta (macOS)

This repository hosts the **release artifacts** (binaries, checksums, install scripts) for the macOS beta of the KodaVPN command-line client. No source code lives here — source is maintained in a private repository and built through our CI. You're looking at the distribution landing for beta testers.

## Install (one command)

```bash
curl -fsSL https://github.com/razurang/kodavpn-releases/releases/latest/download/install-kodavpn.sh | sudo bash
```

Apple Silicon and Intel Macs are both supported (macOS 14 Sonoma or newer). The installer downloads the right binaries for your architecture, verifies SHA-256 checksums against the published `SHA256SUMS`, registers scoped Gatekeeper trust rules for two binary paths, and bootstraps the background daemon — in under a minute.

When you see a green **`✓ KodaVPN installed successfully.`** banner, you're ready to sign in.

## Quickstart

```bash
kv login           # opens your browser for Google sign-in
kv servers         # shows available servers (us1, sg1, de1)
kv connect us1     # connect
kv status          # see current state
kv disconnect      # tear down
```

## Uninstall

```bash
curl -fsSL https://github.com/razurang/kodavpn-releases/releases/latest/download/uninstall-kodavpn.sh | sudo bash
```

## What this repo contains

Each tagged release attaches:

- `kv-darwin-arm64`, `kv-darwin-amd64` — user-facing CLI
- `kvd-darwin-arm64`, `kvd-darwin-amd64` — system daemon
- `com.kodavpn.kvd.plist` — LaunchDaemon configuration
- `install-kodavpn.sh`, `uninstall-kodavpn.sh` — installer scripts
- `SHA256SUMS` — checksums for every asset

Downloads are served over HTTPS from GitHub's CDN.

## About the binaries

The macOS binaries in this beta are **unsigned**. The installer uses `spctl --add --label "KodaVPN Beta"` to grant scoped Gatekeeper trust to the two specific binary paths it installs — Gatekeeper stays fully enabled for everything else on your Mac. Signed, notarized binaries with a Developer ID certificate and a Homebrew tap are planned for the production release.

The embedded OAuth client ID and Firebase Web API key in the CLI binary are non-confidential public-client credentials per [RFC 8252 §8.5](https://datatracker.ietf.org/doc/html/rfc8252#section-8.5). Security comes from the PKCE flow and server-side authorization, not from the secrecy of these values.

## Reporting bugs

Open a bug report using our [beta bug template](https://github.com/razurang/kodavpn-releases/issues/new?template=beta-bug.md). Please include `kv --version`, `sudo tail -50 /var/log/kodavpn/kvd.log` (redact any tokens), `sw_vers`, and the exact `slug/protocol` combo that failed.

Prefer Discord? Join our beta channel — link is shared with each invited tester individually.

## License

The installer scripts, issue templates, and this README are MIT licensed (see [LICENSE](./LICENSE)). The compiled CLI and daemon binaries are proprietary KodaVPN artifacts; licensing for the source code is handled separately in the main project.
