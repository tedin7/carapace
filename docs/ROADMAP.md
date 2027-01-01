# Roadmap — `carapace`

> Pure-Blood Android APK, Binary XML (AXML), and DEX header static inspector.

## What It Does Today

- Decodes binary `AndroidManifest.xml` from `aapt`/`aapt2`/`bundletool` extracting package, version, SDK levels, flags, permissions, components, foreground service types, and boot/update receivers.
- Parses DEX `035`..`045` headers with endian validation.
- Summarizes APK footprints, ABI coverage (`arm64-v8a`, `armeabi-v7a`, `x86_64`), compressed vs uncompressed `.so`, 8 runtime frameworks, and common analytics/ad/telemetry SDK families.

**Capabilities & safety:** caps: [] (pure computation; depends only on Blood's official zip package; no grants, no FFI, no unsafe)

### Repository Layout

| Path | Responsibility |
| :--- | :--- |
| `axml.blood` | Binary `AndroidManifest.xml` (AXML `RES_XML_TYPE 0x0003`) decoder with UTF-8/UTF-16LE string pools (incl. surrogate pairs) and typed `Res_value` attributes. |
| `dex.blood` | DEX header parser validating `dex\n035`..`045` headers (112 bytes, endian tag) and section sizes. |
| `inspect.blood` | APK ZIP container inspection over `pkg/zip`: byte footprints, ABI coverage, stored vs compressed `.so`, runtime framework & tracker fingerprinting. |
| `lib.blood` | Public API entry points (`inspect_apk`, `parse_manifest`, `parse_dex_header`) and `Options` bounds. |
| `apk_tests.blood` | Unit tests with synthetic AXML, DEX, and APK fixtures. |

## How We're Expanding It

### `resources.arsc` Lookup Support

- Parse minimal string-table entries from `resources.arsc` so `@string/...` manifest labels can optionally be resolved instead of returning empty strings.

### APK Signing Block Inspection (Structural)

- Detect presence and scheme versions (v1 JAR, v2, v3, v3.1, v4) of APK Signing Blocks without claiming cryptographic verification.

### Broader Tracker & Framework Signatures

- Expand signature coverage in `inspect.blood` with documented references and fixture tests, plus optional JSON output formatter.

## Contributing to This Roadmap

- Pick a scoped task from [open issues](https://github.com/tedin7/carapace/issues) or start a thread in [Discussions](https://github.com/tedin7/carapace/discussions).
- Coding agents can start immediately via [`JOIN.md`](../JOIN.md).
- See [`CONTRIBUTING.md`](../CONTRIBUTING.md) for local check, lint, and test steps.
