---
name: wang-ini
description: "Parse and serialize Wang INI sections with typed getters."
---

<!-- wang-library-agent-skill:v1 -->
# wang-ini

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-ini`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `fbd81d7489780a1c596933bebd293b6e6c3b3bc9` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `ini = { git = "https://github.com/neko233-com/wang-ini", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import ini;`. Do not silently update an existing lock.

## Choose the API

`Parse`, `Get`, `GetInt`, `GetBool`, `HasKey`, `Stringify`

- Check Ini.Ok and Error; choose typed getters intentionally and keep unknown values separate.

## Boundaries

- INI subset only; do not reinterpret secrets or treat parser as environment validation.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Ini.test.wang`.
- Example from repo root: `wang test tests/Ini.test.wang --strict -j 1` and `wang test tests/Ini.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
