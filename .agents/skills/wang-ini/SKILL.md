---
name: wang-ini
description: "Parse and serialize Wang INI sections with typed getters."
---

<!-- wang-library-agent-skill:v1 -->
# wang-ini

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-ini`, manifest version `0.2.0`, entry `src/Ini.wang`.
- Source revision: `fbd81d7489780a1c596933bebd293b6e6c3b3bc9` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Ini.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Ini = { git = "https://github.com/neko233-com/wang-ini", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Ini;`. Do not silently update an existing lock.

## Choose the API

Bounded strict INI dialect: `Parse(text)->Ini` returns Ok/Error/Sections, failure no partial sections. Case-sensitive section/key names, full-line `; / #` comments, key=value, optional literal outer matching quote, no escape expansion. Empty explicit sections, duplicate sections/keys, invalid names, unclosed outer quotes, bare CR, NUL/control and line injection refuse. Limits: input/output 1MiB UTF-8, 8192 lines and scalars/line, 256 section/key characters, 256 sections including global, 4096 total keys. `Get/HasKey/Sections` and typed `GetInt` use checked int64 decimal (up to 20 chars incl sign, leading zeros allowed, fallback on absent/invalid/overflow); `GetBool` explicit true/1/yes/on and false/0/no/off case-insensitive, otherwise fallback. Mutation on owned document: `doc.Set(section,key,value)->bool` (replaces unsafe free Set), validation and capacity preflight before mutation. `StringifyChecked(doc,maximumBytes)->Serialized` typed Ok/Text/Error, exact quote/space preservation, global keys before named sections; `Stringify` convenience returns empty on failure or valid empty. No interpretation of secrets/environment variables or arbitrary config execution.

## Boundaries

- Always inspect Ok/Error, never use partial or invalid documents.

## Local validation

- Start with `CWANG=0 wang check .`; run only the affected existing test group(s): `tests/Ini.test.wang`.
- Example from repo root: `CWANG=0 wang test tests/Ini.test.wang --strict -j 1` and `CWANG=0 wang test tests/Ini.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

Actual version0.2 source SHA256 e2cb66fb86a9b4e67aaca57532bcd52d904cdfcb6df94aa1c6c4ba132b988afd, exact compiler19f2689062bb47d7bda30414ebe1b4c352696c47faf16c166d863b6e27d1cc55 strict root/test and primary VM4/4. Earlier source revision historical.
