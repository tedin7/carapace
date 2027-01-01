# Changelog

All notable changes to `carapace` are documented in this file.

## [0.1.0] - 2026

### Added
- Binary `AndroidManifest.xml` (AXML `0x0003`) decoder (`axml.blood`) supporting UTF-8 and UTF-16LE string pools (including surrogate pairs) and typed `Res_value` attributes.
- DEX `035`..`045` 112-byte header parser (`dex.blood`) with endian validation.
- Bounded APK ZIP container inspector (`inspect.blood`) summarizing byte footprints, ABI coverage (`arm64-v8a`, `armeabi-v7a`, `x86_64`), stored vs compressed `.so`, 8 runtime frameworks, and common tracker SDK families.
- Configurable `Options` bounds (`lib.blood`), synthetic fixture test suite (`apk_tests.blood`), CI workflow, `JOIN.md`, `docs/ROADMAP.md`, `CONTRIBUTING.md`, and `llms.txt`.
