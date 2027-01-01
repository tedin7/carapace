# Security Policy

## Reporting a Vulnerability

Report security issues privately via GitHub Security Advisories:

https://github.com/tedin7/carapace/security/advisories/new

Include a minimal synthetic APK/AXML/DEX reproducer and your Blood toolchain version.

## Scope & Safety Model

- `carapace` requires `caps: []`, zero `grants`, zero `unsafe`, and zero FFI.
- All untrusted ZIP/AXML/DEX inputs are guarded by configurable bounds in `Options`: `max_apk_bytes` (256 MiB), `max_entries` (32,768), `max_manifest_bytes` (4 MiB), `max_strings` (65,536), `max_chunks` (65,536), `max_attributes` (256), `max_dex_bytes` (16 MiB), `max_dex_files` (8).
- Note: `carapace` does not verify APK Signing Scheme cryptographic signatures.
- Highest-priority reports: parser loops, integer overflows in chunk/string-pool offsets, zip-bomb bypasses, or unhandled UTF-16 surrogate pair decoding failures.
