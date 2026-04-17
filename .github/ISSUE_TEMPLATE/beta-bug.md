---
name: Beta bug report
about: Report a bug found while using the macOS CLI beta
title: "[beta] "
labels: ["bug", "beta"]
assignees: []
---

<!--
Thanks for testing the KodaVPN macOS CLI beta!

Please fill out the sections below. The more detail you provide, the faster we
can reproduce and fix. Redact any OAuth tokens or email addresses from log
excerpts before posting.
-->

## What happened

<!-- One or two sentences describing the symptom. Example: `kv connect us1` returns 'connected' but `curl ifconfig.me` still shows my real IP. -->

## What you expected to happen

<!-- Example: After `kv connect us1`, `curl ifconfig.me` should show the VPN server's IP. -->

## Environment

- `kv --version` output:
  ```
  <paste here>
  ```
- `kvd --version` output (from `sudo /usr/local/libexec/kodavpn/kvd --version`):
  ```
  <paste here>
  ```
- macOS version (`sw_vers`):
  ```
  <paste here>
  ```
- Apple Silicon or Intel (`uname -m`):
  ```
  <paste here>
  ```

## Reproduction

- Slug + protocol combination that failed (e.g. `us1` with `--protocol stealth`):
- Steps to reproduce:
  1.
  2.
  3.

## Daemon log tail

Last 50 lines of `/var/log/kodavpn/kvd.log`. **Redact any OAuth tokens, Firebase refresh tokens, or session identifiers.**

```
sudo tail -50 /var/log/kodavpn/kvd.log
```

```
<paste here>
```

## Additional context

<!-- Network conditions (corporate firewall, DPI-blocking ISP, hotspot), other VPNs running, recent macOS updates, anything unusual. -->
