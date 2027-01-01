# AGENTS.md

This is a Blood package (`package.blood` + `.blood` files).

- Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood map --sig` for exported package signatures.
- Run `blood check --all-errors`, `blood lint`, and `BLOOD_NO_VERDICT_CACHE=1 blood test` after edits.
- Keep `caps: []`, zero `grants`, zero `unsafe`, and zero FFI (depends only on official `pkg/zip`).
- Preserve all bounds in `Options` (`max_apk_bytes`, `max_entries`, `max_manifest_bytes`, `max_strings`, `max_chunks`, `max_attributes`, `max_dex_bytes`, `max_dex_files`). Use synthetic fixtures in `apk_tests.blood`.
