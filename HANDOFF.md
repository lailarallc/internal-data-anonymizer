# internal-data-anonymizer — Handoff Log

Session-by-session state. Updated by /log mid-session and /wrap at
session end.

For durable choices, see DECISIONS.md.
For the current work arc, see PLAN.md.
For things that didn't work, see FAILURES.md.

---

## 2026-12-16 — /improve pass #3 (batch run, no owner interview)

**Branch / worktree:** `claude/improve-2026-12-16` at `C:/Users/mssha/projects/published/internal-data-anonymizer-improve-2026-12-16`. Local commits only; not pushed, not merged.

**Started from:** 2026-09-23 audit-only entry (5 important findings). Client-mode work it called unmerged had been merged by PR #1 (2026-08-10).

**Did:** Shaped collisions now re-draw instead of suffixing (format-preserve, plus email/phone/UPC fakes); engagement.yml `types` override now sets the strategy and rejects unknown/"empty"; a numeric `types` override can't become a passthrough (code-review catch); INPUT-SPEC brought in line with client-mode numeric handling; client-mode.yml stale v0.2.1 comments and per-repo secret hint fixed; suffix-fallback test tightened. Code review (7 reviewers): 3 findings above the confidence gate, 2 fixed, 1 deferred.

**How tests were run:** system Python 3.13 (pandas 2.3.3, matches the `<3` pin), `PYTHONPATH=<worktree>/backend;<scratch>/eng022/lib/src` where eng022 is `git archive v0.2.2 lib` of engagement-template (the CI pin). The shared checkout's `backend/.venv` has pandas 3.0.3, outside the `pandas<3` pin, and no lailara_engagement, so client-mode tests skip there.

**State:** 165 tests pass (146 + 19 new). CI command (`pytest backend/tests/test_client_mode.py`) 16 pass. gitleaks clean (history + tree). Engagement guard and canonical drift gate clean.

**Next:** (1) Owner: review and merge the branch. (2) Widen client-mode CI to `pytest backend/tests` so engine/detector tests run in CI. (3) Fix the same stale comments/secret hint at the source, engagement-template. (4) Rebuild `backend/.venv` from requirements.txt (pandas<3). Other deferrals in PLAN.md arc #3. Next /improve 2027-03-16.

## Needs you
- Merge `claude/improve-2026-12-16` (batch rule: no push/merge).
- Branches left by earlier sessions, untouched: local `client-mode-2026-08` (1 commit ahead of origin/main: an alternate copy of the 2026-09-23 audit commit) and `u19-bootstrap` / `origin/u19-bootstrap` (d892fe6, U19 bootstrap, unmerged). Decide keep or delete.

---

## 2026-07-31 11:05 — /improve pass #2 + code review + UI review

**Started from:** v1 shipped; 2026-05-22 pass fixed 11 findings. HANDOFF stale (4 commits since, no /wrap), /improve overdue (was due 2026-06-22).

**Did:** Ran /improve (audit + 3 parallel ce reviewers), UI review, fixed all 12 findings in 8 commits. CRITICAL: export failed open — columns set to hash/fake/format-preserve exported real values when a mapping was missing (whole-column miss, or new values in a second file). Now fails closed + generates missing mappings on demand at export (deterministic, so identical output). Also: jitter blanks non-numeric cells instead of leaking them (+ pin pandas<3); CSV/formula-injection neutralized on csv/xlsx export; blank cells stay blank; jitter preview now matches export; JSON reader parity; all read_file calls offloaded to threads (incl. the one inside apply_mappings — caught at the wrap sibling gate); typed Pydantic request bodies; id-format path guards; generic error messages; dead-branch/dup-payload/naming cleanups; npm audit fix (4 vulns → 3 low). Verified the leak fix end-to-end in the live app (hash column, no generate step → hashed output, 0 originals leaked).

**State:** 107 tests pass (81 + 26 new), frontend builds clean, npm audit 3 low (SvelteKit-3-only, deferred). Working tree clean, all on main. 9 commits ahead of origin — NOT pushed.

**Next:** Optional, all pre-existing/tracked, none blocking: (a) integer-jitter `.0` fidelity (`zip_code`→`90795.0`, because read_file yields strings) + whether zip_code should auto-jitter at all; (b) align parquet reader NA handling with csv/xlsx/json (only unaligned format reader); (c) dedupe the project-seed formula shared by export.py + columns._project_seed; (d) UI review only covers `/` — seed a project to cover /projects/[id]/* routes. Next /improve due ~2026-10-31.

---

## 2026-05-22 18:15 — Full /improve pass + dependency upgrades

**Started from:** v1 shipped, code review and dep audit done, /improve not yet run. User lost track of project state.

**Did:** Ran /improve audit (manual + automated). Fixed all 11 findings: jitter export data leak (critical), _infer_dtype crash (critical), hash column isolation, null_rate for CSVs, integer jitter tie-breaking, LIKE wildcard escaping, usecols support, async profiling, filtered export mappings, review page api.ts migration. Fixed 4 a11y warnings. Upgraded Vite 5→6.4, vite-plugin-svelte 4→5, SvelteKit 2.61, plus patch upgrades to Svelte, Faker, pandas, numpy, uvicorn, python-multipart.

**State:** All 81 tests pass, frontend builds with zero warnings. All deps at latest compatible versions. 3 remaining low-severity npm audit issues (cookie in SvelteKit 2.x, unfixable without SvelteKit 3). Next /improve due 2026-06-22.

**Next:** Project is in good shape. Options: browser-test jitter export fix with real data, or verify unchecked definition-of-done items in PLAN.md, or move to other projects.

---

## 2026-05-16 23:00 — Browser testing, bug fixes, README, ship

**Started from:** All 10 units implemented, 81 tests passing, not yet browser-tested.

**Did:** End-to-end browser walkthrough of full flow. Fixed 3 bugs (strategy select reset, file list on project page, leading-zero preservation). Wrote README with worked example. Merged to main, pushed, set public.

**State:** Shipped. Repo public at github.com/MsShawnP/internal-data-anonymizer. App works end-to-end for happy path. Minor known issue: "name" type doesn't distinguish person vs product names.

**Next:** Arc complete. Future work if returning: (a) person-name vs product-name detection, (b) zip code as format-preserving type, (c) portfolio piece.

---

## 2026-05-16 — All 10 implementation units complete

**Started from:** Plan approved after `/ce:brainstorm` → `/ce:plan` → `/ce:doc-review`.

**Did:**
- Implemented all 10 units of `docs/plans/2026-05-16-001-feat-data-anonymizer-plan.md`
- Backend: FastAPI routers (projects, upload, columns, mappings, export), services (detector, engine, jitter, applier, ingest), custom Faker providers (retail, identifiers, patterns)
- Frontend: Dashboard, upload page, review page (strategy confirmation + mapping review phases), export page, reverse lookup, all components (ColumnCard, MappingTable, PatternRuleEditor, Histogram, SearchBar, DataPreview)
- 81 backend tests passing
- Frontend builds cleanly (`npm run build`)
- Branch: `feat/data-anonymizer-core` (not yet pushed/merged to main)

**Key files:**
- Backend entry: `backend/app/main.py`
- Frontend routes: `frontend/src/routes/`
- Plan: `docs/plans/2026-05-16-001-feat-data-anonymizer-plan.md`

**State:** Feature-complete per plan. Not yet browser-tested end-to-end.

**Next:**
1. Start dev servers (`scripts/dev.ps1`) and walk through the full flow in browser
2. Fix any UI issues found during manual testing
3. Write README with worked example
4. Merge to main, push

---

## 2026-05-16 — Project initialized

**Started from:** New project setup.

**Did:** Created repo, set up CLAUDE.md/DECISIONS.md/HANDOFF.md/PLAN.md/
FAILURES.md, configured project structure. Ran /clarify, /ce:brainstorm,
/ce:plan to produce full implementation plan.

**State:** Plan approved, ready for implementation.

**Next:** Run /ce:work to execute the plan.

---

## 2026-12-21 13:44

**What changed:** SvelteKit moved to 2.70.4 and the other build tools updated within their major versions; cookie held at 0.7.2 or later by an npm override.

**Why:** OPEN-ITEMS #75: Dependabot and code-scan alerts.

**State:** The new build matches the old one pixel for pixel at 1440 and 375. It has no frontend tests. Nothing visitors see changed. Four SvelteKit alerts stay open: their only fix is version 3, and they concern server features this static site does not use.

**Next:** Nothing open from this change.

---

## 2026-12-23 23:06

**What changed:** Voice v3 replaces the Economist style bullet.

**Why:** Shawn approved voice v3 on 2026-12-23; it replaces the Economist voice.

**State:** `CLAUDE.md` only; no code or figure changed.

**Next:** Nothing open from this change.

---
