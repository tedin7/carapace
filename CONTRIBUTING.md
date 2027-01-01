# Contributing to `carapace`

Thanks for contributing to `carapace`! Contributions from both humans and coding agents are welcome. For a fast agent-ready prompt, see [`JOIN.md`](JOIN.md).

## Requirements

- [Blood](https://github.com/anomalyco/blood) toolchain `0.0.28` (verified in CI)

## Project Layout

| Path | What Lives Here |
| :--- | :--- |
| `axml.blood` | Binary `AndroidManifest.xml` (AXML `RES_XML_TYPE 0x0003`) decoder with UTF-8/UTF-16LE string pools (incl. surrogate pairs) and typed `Res_value` attributes. |
| `dex.blood` | DEX header parser validating `dex\n035`..`045` headers (112 bytes, endian tag) and section sizes. |
| `inspect.blood` | APK ZIP container inspection over `pkg/zip`: byte footprints, ABI coverage, stored vs compressed `.so`, runtime framework & tracker fingerprinting. |
| `lib.blood` | Public API entry points (`inspect_apk`, `parse_manifest`, `parse_dex_header`) and `Options` bounds. |
| `apk_tests.blood` | Unit tests with synthetic AXML, DEX, and APK fixtures. |

## Local Checks

Use the fast dev loop while iterating, then run the full CI gate before opening a PR:

```sh
# Fast inner loop
blood check --all-errors
blood test --dev

# Full verification gate (matches CI)
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

## Guidelines

1. **Preserve capability boundaries:** caps: [] (pure computation; depends only on Blood's official zip package; no grants, no FFI, no unsafe). Do not add unnecessary capabilities, `unsafe`, or third-party dependencies.
2. **One focused change per PR:** Keep diffs minimal and add deterministic unit tests for behavior changes.
3. **Public hygiene:** Use a noreply Git commit email; never commit secrets, tokens, private paths, or personal data.
4. **Honest verification:** List the exact commands you ran in your PR description. If you did not run optional checks (root-only kernel tests, Android device builds, or WASM smoke tests), say so clearly.

## PR Checklist

- [ ] Focused diff addressing a single issue or feature
- [ ] `blood check --all-errors` passes
- [ ] `blood lint` reports 0 findings
- [ ] `BLOOD_NO_VERDICT_CACHE=1 blood test` passes
- [ ] Tests added/updated for new behavior or bug fixes
- [ ] Documentation (`README.md`, `docs/ROADMAP.md`, `llms.txt`) updated if public API or limits changed
- [ ] Contributions are licensed under MIT (see [`LICENSE`](LICENSE))
