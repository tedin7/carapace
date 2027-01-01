# carapace

[![BloodPkg](https://bloodpkg.org/badge/tedin7/carapace.svg)](https://bloodpkg.org/pkg/tedin7/carapace/)

[![CI](https://github.com/tedin7/carapace/actions/workflows/ci.yml/badge.svg)](https://github.com/tedin7/carapace/actions/workflows/ci.yml) &nbsp; [Roadmap](docs/ROADMAP.md) · [Join with an agent](JOIN.md) · [Contributing](CONTRIBUTING.md) · [llms.txt](llms.txt)

Pure-Blood Android APK, Binary XML (AXML), and DEX header inspector (`caps: []`, zero FFI, zero `unsafe`).

Independent project, not part of Blood.

## Features

- **Binary `AndroidManifest.xml` (AXML) decoder:** parses `RES_XML_TYPE` (`0x0003`) chunks produced by `aapt` / `aapt2` / `bundletool`, supporting both UTF-8 and UTF-16LE string pools (including UTF-16 surrogate pairs) and typed `Res_value` attributes.
- **Manifest metadata extraction:** package name, `versionCode` / `versionCodeMajor`, `versionName`, `minSdkVersion`, `targetSdkVersion`, `debuggable`, `largeHeap`, `allowBackup`, `hasCode`, deduplicated `uses-permission` entries, component counts (`activity`, `service`, `receiver`, `provider`), `foregroundServiceType` count, and boot/update wake receivers (`BOOT_COMPLETED`, `LOCKED_BOOT_COMPLETED`, `MY_PACKAGE_REPLACED`).
- **DEX header parser:** validates `dex\n035`..`045` headers (112 bytes, endian tag) and reads `file_size`, `string_ids_size`, `type_ids_size`, `proto_ids_size`, `field_ids_size`, `method_ids_size`, and `class_defs_size`.
- **APK ZIP container inspection:** built on Blood's official `pkg/zip` with bounded budgets. Summarizes APK/DEX/native `.so`/assets/resources byte footprints, ABI coverage (`arm64-v8a`, `armeabi-v7a`, `x86_64`), stored vs compressed `.so` counts, runtime framework fingerprinting (`Native`, `Flutter`, `ReactNative`, `HybridWebView`, `Unity`, `Unreal`, `XamarinMaui`, `EmbeddedBrowser`), and common analytics/ad/telemetry SDK families.

## Install

Requires Blood `0.0.23`. Blood is pre-alpha, so APIs may evolve with compiler releases.

```sh
blood pkg add github:tedin7/carapace@v0.1.0 --name carapace
blood pkg lock
```

Or in `package.blood`:

```blood
deps: [
    Dep {
        name: "carapace"
        source: .Git { url: "https://github.com/tedin7/carapace", tag: "v0.1.0" }
    }
]
```

## Quick Start

```blood
let report = carapace.inspect_apk(apk_bytes)?
let pkg = report.manifest.package_name
let runtime = report.runtime
let trackers = report.trackers.len()
```

To inspect only a raw binary `AndroidManifest.xml` or a 112-byte DEX header:

```blood
let manifest = carapace.parse_manifest(axml_bytes)?
let dex = carapace.parse_dex_header(dex_bytes)?
```

## Capabilities and Grants

- `caps: []` (pure computation; performs no filesystem, network, process, or clock I/O).
- No `grants` required (depends only on Blood's official `zip` package, which also requires no host capabilities).
- No `allow_ffi` or `unsafe`.

## Limits

- Does not resolve Android `resources.arsc` string/integer resource references (`@string/...` values remain empty when an attribute stores a resource reference instead of a literal string).
- Does not verify APK Signing Scheme v2/v3/v4 cryptographic signatures.
- Does not disassemble Dalvik bytecode or parse full DEX class/method tables (reads DEX headers only when `Options.parse_dex_headers` is set to `true`).
- All bounds in `Options` (`max_apk_bytes`, `max_entries`, `max_manifest_bytes`, `max_strings`, `max_chunks`, `max_attributes`, `max_dex_bytes`, `max_dex_files`) can be tightened or raised per call.

## Disclosure

Designed, implemented, and tested with AI assistance.
