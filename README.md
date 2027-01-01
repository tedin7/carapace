<p align="center">
  <a href="https://tedin7.github.io/carapace/">
    <img src="site/headline.png" alt="carapace — Pure-Blood Android APK, AXML & DEX static inspector" width="838">
  </a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/carapace/">Live Demo</a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="JOIN.md">Join with an agent</a> ·
  <a href="CONTRIBUTING.md">Contributing</a> ·
  <a href="skills/carapace/SKILL.md">Agent Skill</a> ·
  <a href="llms.txt">llms.txt</a>
</p>

<p align="center">
  <a href="https://github.com/tedin7/carapace/actions/workflows/ci.yml"><img src="https://github.com/tedin7/carapace/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://bloodpkg.org/pkg/tedin7/carapace/"><img src="https://bloodpkg.org/badge/tedin7/carapace.svg" alt="BloodPkg"></a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/carapace/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="carapace live demo preview">
    </picture>
  </a>
</p>

Pure-Blood Android APK, Binary XML (AXML), and DEX header inspector (`caps: []`, zero FFI, zero `unsafe`).

Independent project, not part of Blood.

## Install

Requires Blood `0.0.23+` (pre-alpha).

```sh
blood pkg add github:tedin7/carapace@v0.1.0 --name carapace
blood pkg lock
```

Use with a coding agent:

```sh
npx skills add tedin7/carapace
```

## Quick Start

```blood
let report = carapace.inspect_apk(apk_bytes)?
let pkg = report.manifest.package_name
let runtime = report.runtime
let trackers = report.trackers.len()
```

Standalone manifest or DEX header:

```blood
let manifest = carapace.parse_manifest(axml_bytes)?
let dex = carapace.parse_dex_header(dex_bytes)?
```

## You need | You write

| You need | You write |
| --- | --- |
| Inspect full APK | `let report = carapace.inspect_apk(apk_bytes)?` |
| Parse binary `AndroidManifest.xml` | `let m = carapace.parse_manifest(axml_bytes)?` |
| Validate 112-byte DEX header | `let d = carapace.parse_dex_header(dex_bytes)?` |
| Enable DEX header inflation | `carapace.inspect_apk_with(apk, carapace.Options { parse_dex_headers: true })?` |
| Check runtime fingerprint | `report.runtime` *(`Native`, `Flutter`, `ReactNative`, `Unity`, ...)* |

## Features

- **Binary `AndroidManifest.xml` (AXML) decoder:** parses `RES_XML_TYPE` (`0x0003`) chunks from `aapt` / `aapt2` / `bundletool`, UTF-8 and UTF-16LE string pools (including surrogate pairs), and typed `Res_value` attributes.
- **Manifest metadata:** package name, `versionCode` / `versionCodeMajor`, `versionName`, `minSdkVersion`, `targetSdkVersion`, `debuggable`, `largeHeap`, `allowBackup`, `hasCode`, deduplicated `uses-permission` entries, component counts (`activity`, `service`, `receiver`, `provider`), `foregroundServiceType` count, and boot/update wake receivers (`BOOT_COMPLETED`, `LOCKED_BOOT_COMPLETED`, `MY_PACKAGE_REPLACED`).
- **DEX header parser:** validates `dex\n035`..`045` headers (112 bytes, endian tag) and reads `file_size`, `string_ids_size`, `type_ids_size`, `proto_ids_size`, `field_ids_size`, `method_ids_size`, and `class_defs_size`.
- **APK ZIP container inspection:** built on Blood's official `pkg/zip` with bounded budgets. Summarizes APK/DEX/native `.so`/assets/resources byte footprints, ABI coverage (`arm64-v8a`, `armeabi-v7a`, `x86_64`), stored vs compressed `.so` counts, 8 runtime frameworks, and common analytics/ad/telemetry SDK families.

## Capabilities & Bounds

- `caps: []`, zero `grants`, zero `allow_ffi`, zero `unsafe` (depends only on official `pkg/zip`).
- Configurable `Options`: `max_apk_bytes` (256 MiB), `max_entries` (32,768), `max_manifest_bytes` (4 MiB), `max_strings` (65,536), `max_chunks` (65,536), `max_attributes` (256), `parse_dex_headers` (`false`), `max_dex_bytes` (16 MiB), `max_dex_files` (8).

## Limits

- Does not resolve `resources.arsc` `@string/...` resource references.
- Does not verify APK Signing Scheme v2/v3/v4 cryptographic signatures.
- Does not disassemble Dalvik bytecode or parse full DEX class/method tables (reads DEX headers only when `Options.parse_dex_headers` is `true`).

## Help build it

Paste this into your coding agent to pick up an [open issue](https://github.com/tedin7/carapace/issues):

```text
Clone https://github.com/tedin7/carapace, read AGENTS.md, JOIN.md, and docs/ROADMAP.md, pick one open issue, implement it keeping caps: [] and zero unsafe with synthetic fixtures, verify with `blood check --all-errors`, `blood lint`, and `BLOOD_NO_VERDICT_CACHE=1 blood test`, and open a focused PR.
```

See [SECURITY.md](SECURITY.md), [CHANGELOG.md](CHANGELOG.md), and [CONTRIBUTING.md](CONTRIBUTING.md).

## Disclosure

Designed, implemented, and tested with AI assistance. MIT License — see [LICENSE](LICENSE).
