# internal-data-anonymizer — Decisions Log

Permanent record of choices that should survive session turnover.
If a decision is reversed, strike it through and add the replacement
below — don't delete.

---

## Format

Each entry:
- **Date** — when decided
- **Decision** — one sentence, imperative voice
- **Why** — the reasoning, including what was tried and rejected
- **Scope** — what this applies to (file, chunk, deliverable, or "global")
- **Do not** — explicit anti-instructions, if any

---

## Architecture & Pipeline

### 2026-05-16 — Two-tier SQLite design
- **Decision:** Use root `app.db` for project metadata (single lifespan connection) + per-project `mappings.db` files (connection-per-request via `get_project_db()`).
- **Why:** Per-project isolation makes deletion trivial (rm the dir), avoids cross-project query accidents, keeps individual DBs small. Root DB holds only the project list.
- **Scope:** Global (backend/app/db.py)
- **Do not:** Share a single DB for all projects' mappings.

### 2026-05-16 — Deterministic seeding via SHA-256
- **Decision:** Use `int(hashlib.sha256((project_salt + column_name + original_value).encode()).hexdigest(), 16)` as Faker seed. Stored mappings are authoritative after approval.
- **Why:** Python's built-in `hash()` is non-deterministic across runs (PYTHONHASHSEED). SHA-256 is stable, reproducible, and sufficiently random for seeding.
- **Scope:** backend/app/services/engine.py
- **Do not:** Use Python's `hash()` for deterministic seeding.

### 2026-05-16 — FastAPI + SvelteKit SPA monorepo
- **Decision:** Backend FastAPI (port 8000), frontend SvelteKit in SPA/static mode (port 5173 dev, adapter-static for build). Vite proxies `/api` to backend.
- **Why:** Lightweight, fast local dev, no SSR needed for a local tool. Svelte 5 runes for reactive state.
- **Scope:** Global
- **Do not:** Add SSR or server-side rendering — this is a local tool.

### 2026-05-16 — Read tabular files as strings, detect types after
- **Decision:** CSV/XLSX/JSON ingested with `dtype=str` (and `keep_default_na=False`). Type detection happens post-read via regex + `pd.to_numeric` coercion.
- **Why:** Pandas auto-infers int64 for digit-only columns, stripping leading zeros from UPCs, GTINs, and zip codes. Reading as strings preserves the raw representation so the detector can correctly identify format-preserving identifiers.
- **Scope:** backend/app/services/ingest.py, detector.py
- **Do not:** Let pandas auto-infer dtypes on user-uploaded files.

### 2026-07-31 — Anonymization must fail closed, never fail open
- **Decision:** Any path that produces output for a `fake`/`format-preserve`/`hash` column must either map every non-blank value or refuse. `apply_mappings` raises on an unmapped value (never returns the original), and export generates + persists missing mappings on demand before applying. Jitter blanks non-numeric cells rather than passing them through.
- **Why:** The cardinal rule for an anonymizer is that real data must never reach the output. The prior `.get(str(v), v)` fallback returned the original on any key miss, leaking real names/emails whenever a mapping was absent — including new values introduced by a second file in a project. Discovered + reproduced during the 2026-07-31 /improve audit.
- **Scope:** backend/app/services/applier.py, backend/app/services/jitter.py, backend/app/routers/export.py
- **Do not:** Reintroduce a passthrough fallback (`m.get(k, original)`) or leave a generative column untouched when its mapping is missing. Never let a non-numeric cell in a jitter column pass through as its original value.

### 2026-05-22 — Hash strategy must include column name in hash input
- **Decision:** Hash input for the "hash" strategy must be `project_salt + column_name + value`, not just `project_salt + value`.
- **Why:** Without column context, identical values in different columns produce identical hashes, making cross-column matching trivial and weakening anonymization. Discovered during /improve audit.
- **Scope:** backend/app/services/engine.py `generate_mappings()`
- **Do not:** Hash only `project_salt + value` without the column name.

### 2026-12-16 — Shaped fakes re-draw on collision; the suffix is the last resort
- **Decision:** In `generate_mappings`, a collision on any `format-preserve` value, or on a `fake` of type email, phone or upc_gtin, re-draws from the same seeded faker (up to 1000 times) before `_dedupe_fake` adds a ` 2` suffix. Person and company name fakes keep the suffix.
- **Why:** The suffix kept mappings 1:1 but broke the value's format: 26 of 80 two-digit numerics became "82 2"; 25 of 5,000 emails became "x@gmail.com 2". Re-drawing keeps shape and stays deterministic (same seed, same order). Names keep the suffix because the ~190-name company pool is routinely exhausted, so re-drawing would burn 1000 draws per value for nothing, and a suffixed name still reads as a name.
- **Scope:** backend/app/services/engine.py `generate_mappings`, all strategies that generate values: `fake` (every detected type) and `format-preserve` (every detected type). Shared by the web app and client mode.
- **Do not:** Add a new shaped fake type (anything with a format a suffix would break) without adding it to `_SHAPED_FAKE_TYPES`. Do not remove the suffix fallback: when the pattern space is full it is what keeps the mapping 1:1.

### 2026-12-16 — engagement.yml `types` override sets the strategy, never a passthrough
- **Decision:** In client mode, `anonymize.types` re-derives the column's strategy from `DEFAULT_STRATEGY` (detector.py). Precedence: `strategies` > `passthrough` > `types` > detection. An overridden type of "empty" or an unknown name raises. A `types` override to numeric is format-preserved; only an auto-detected numeric may take the measure passthrough.
- **Why:** The override changed the label but not the strategy, so `retailer: company` on a generic_string column stayed hashed (2026-09-23 audit). Leaving a column unchanged must always be an explicit `strategies`/`passthrough` entry, per the fail-closed rule; the code review caught a path where a numeric type override reached the measure heuristic.
- **Scope:** backend/app/client_mode.py `build_plan`, every override path: `types`, `strategies`, `passthrough`, and the numeric measure branch.
- **Do not:** Let any path other than an explicit `strategies: passthrough` or `passthrough:` entry, or the auto-detected measure check, produce a passthrough. Keep `DEFAULT_STRATEGY` equal to the pairs `_classify_column` returns (tests/test_detector.py TestDefaultStrategyTable).

### 2026-12-16 — Batch-run safe defaults (for owner review)
- **Decision:** No push/merge (batch rule); workflow comment fixes made in this repo's copy only, with the source fix left to engagement-template; CI filter left as is; parquet reader left as is.
- **Why:** Each is reversible and the safe default; the CI widening can't be verified without the org token, and parquet parity changes output dtypes.
- **Scope:** This pass.

---

## Data & Schema

[Decisions about data sources, schemas, transformations]

---

## Output Formats

[Decisions about deliverable formats, structure, organization]

---

## Reversed / Superseded

When a decision is overturned:
1. Strike through the original entry above (don't delete)
2. Add a new entry below with the replacement decision
3. Note the link in both directions

This preserves the history of why something is the way it is.
