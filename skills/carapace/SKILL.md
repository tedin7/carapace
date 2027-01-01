---
name: carapace
description: Use when working with `carapace` (tedin7/carapace) — the pure-Blood Android APK, binary `AndroidManifest.xml` (AXML `0x0003`), and DEX (`035`..`045`) static inspector (`caps: []`, zero unsafe, zero FFI).
---

# carapace — Pure-Blood Android APK, AXML & DEX Inspector

`carapace` (`v0.1.0`) statically inspects Android APK ZIP containers (via Blood's official `pkg/zip`), binary `AndroidManifest.xml` (`RES_XML_TYPE 0x0003`), and DEX headers (`dex\n035`..`045`) with `caps: []`, zero `unsafe`, and zero FFI.

## Install

```sh
blood pkg add github:tedin7/carapace@v0.1.0 --name carapace
blood pkg lock
```

Required capabilities: `caps: []` (none). Depends only on official `zip` package.

## Inspect Live Signatures

```sh
blood map --sig
```

## Key API (`namespace carapace`)

- `carapace.inspect_apk(apk_bytes)` — full bounded APK inspection report (manifest, footprints, ABIs, runtime, trackers)
- `carapace.inspect_apk_with(apk_bytes, opts)` — custom `Options` bounds (`max_apk_bytes`, `max_entries`, `max_manifest_bytes`, `max_strings`, `max_chunks`, `max_attributes`, `parse_dex_headers`, `max_dex_bytes`, `max_dex_files`)
- `carapace.parse_manifest(axml_bytes)` — standalone binary `AndroidManifest.xml` decoder (UTF-8 & UTF-16LE string pools incl. surrogate pairs)
- `carapace.parse_dex_header(dex_bytes)` — standalone 112-byte DEX header validator and section-size reader
- `RuntimeKind`: `Native`, `Flutter`, `ReactNative`, `HybridWebView`, `Unity`, `Unreal`, `XamarinMaui`, `EmbeddedBrowser`
- `TrackerKind`: `GoogleAds`, `FirebaseAnalytics`, `FirebaseCrashlytics`, `MetaSdk`, `AppsFlyer`, `Adjust`, `OneSignal`, `Sentry`, `AppLovin`, `IronSource`, `UnityAds`, `ByteDancePangle`, `Mixpanel`, `Amplitude`, ...

## Verification

1. `blood check --all-errors`
2. `BLOOD_NO_VERDICT_CACHE=1 blood test`
3. `blood lint`
