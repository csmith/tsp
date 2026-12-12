# Changelog

## 1.3.6 - 2026-12-12

- Update golang.org/x/net to 0.64.0 (GO-2026-7051)

## 1.3.5 - 2026-12-11

- Update to Go 1.27.5 (GO-2026-7051, CVE-2026-97044)
- Dependency updates

## 1.3.4 - 2026-12-04

- Bump Tailscale version to enable PQC handshakes
- Fix a flood of connection errors being logged at shutdown
- Dependency updates

## 1.3.3 - 2026-11-12

- Update to Go 1.27.4

## 1.3.2 - 2026-11-06

- Dependency updates

## 1.3.1 - 2026-10-24

- Built with Go 1.27.3, which distrusts compromised intermediate certificates
  in `crypto/x509` (GO-2026-6809).
- Dependency updates

## 1.3.0 - 2026-10-09

- Dependency updates

## 1.2.0 - 2025-11-06

- Dependency updates

## 1.1.0 - 2025-05-07

- Added support for setting the log format via the `LOG_FORMAT` env var.
  Accepts either `text` (the default) or `json`.

## 1.0.0 - 2025-05-02

_Initial release._
