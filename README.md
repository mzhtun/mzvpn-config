# MZVPN Config

Signed remote config for the MZVPN app (Android / Windows / Ubuntu).

- `config.json` — subscription URLs + curated server URIs the app should use.
- `config.sig` — base64 ECDSA P-256 (SHA-256) signature of the exact
  `config.json` bytes. The app verifies it against an embedded public key
  before trusting the config; on any failure it falls back to built-in URLs.

Curated servers (`servers.vless` / `servers.hysteria2`) are shown first in
the app. Only add servers that have been tested working.
