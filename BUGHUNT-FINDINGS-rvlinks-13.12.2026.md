# BUGHUNT Findings Report — rvlinks — 13.12.2026

**Repository:** rvlinks (`sanskrit-lexicon/rvlinks`)
**Date:** 2026-12-13
**Base audited:** `origin/gh-pages` @ `5b70510` (default branch, pre-fix state; blob URLs below pinned there)
**MG Ruling:** 26-09-2026: nightly, one repo, auto-fix HIGH
**Elapsed:** ~40 minutes

_Created: 13-12-2026 · Last updated: 13-12-2026_

_Dr. Mārcis Gasūns_

---

## Scope and method

Read-only static hunt over the true default-branch (`gh-pages`) code surface — `rvtest.py`, `make_hymns_01.py`, `prep_source.py`, `keep_griffith_fix.py`, `make_cards.py`, `work/missing_translations.py`, `redo.sh`, `clean.sh`, `.github/workflows/` — plus live probes against the committed data (`RV_sa-hn-ru-de-en_1.html`, `rvhymns/`, `cards/`). Every finding carries file:line + evidence actually executed this run.

**Method note:** the shared clone sat on a stale, unpushed local branch (`bughunt-12122026` @ `2a590bc`) whose `make_hymns_01.py` diverges from `gh-pages` (Python-2-only prints there; the `gh-pages` copy is already clean). All findings were re-verified against `origin/gh-pages` before reporting — see [L-4](#l-4-stale-local-branch-hazard-local-only-not-on-origin).

---

## HIGH

### H-1. Error handler itself crashes: `analyze_hymns()` → AttributeError (FIXED this run)

- **File:** [work/missing_translations.py, lines 213–216 @ 5b70510](https://github.com/sanskrit-lexicon/rvlinks/blob/5b70510eb0f2ab1285b66270c782a29da34a4c94/work/missing_translations.py#L213-L216)
- **Bug:** when a translation line does not match `^<p class="<code">`, the code prints `Anomaly at <verseid>` and then **falls through to `m.group(1)` on the `None` match** — `AttributeError: 'NoneType' object has no attribute 'group'`, exit 1, no output file written. The tool dies on exactly the anomalous data class it exists to flag — a swallowed error converted into a crash with zero diagnostics.
- **Triggerable contract gap:** `parse_verse()` accepts leading spaces and ANY paragraph class (`^ *<p class="(.*?)">`, [line 160](https://github.com/sanskrit-lexicon/rvlinks/blob/5b70510eb0f2ab1285b66270c782a29da34a4c94/work/missing_translations.py#L160)), while `analyze_hymns()` accepts neither ([line 213](https://github.com/sanskrit-lexicon/rvlinks/blob/5b70510eb0f2ab1285b66270c782a29da34a4c94/work/missing_translations.py#L213)) — any such line reaching `tranlines` detonates the path.
- **Evidence (executed this session):**
  - Synthetic anomaly fixture → `Anomaly at rv01.001.001` + full `AttributeError` traceback, exit 1, **no output file**
  - Full real-data run (`rvhymns/`, 1028 files): exit 0, 956 rows — green today, latent on first anomaly
- **Severity:** HIGH — crash + broken error contract
- **Fix (Phase 3):** PR [#14](https://github.com/sanskrit-lexicon/rvlinks/pull/14) — merged as `124c906`, 1 attempt, no revert: print the offending line + `exit(1)`, matching the existing `parse_verse error 1` fail-loud pattern. Post-fix verification: fixture now exits with a clear message and **no traceback**; full real-data rerun **byte-identical** to the pre-fix run (956 rows).

### H-2. Data corruption persists in the published source document (NOT auto-fixed — GTD row filed)

- **File:** [RV_sa-hn-ru-de-en_1.html @ 5b70510](https://github.com/sanskrit-lexicon/rvlinks/blob/5b70510eb0f2ab1285b66270c782a29da34a4c94/RV_sa-hn-ru-de-en_1.html)
- **Bug:** 5,530 lines of the published 12.4 MB Ṛg Veda source document carry the Private-Use char U+E003 (`ord` 57347) where a visarga belongs.
- **Evidence (executed this session):** `grep -c $'\uE003' RV_sa-hn-ru-de-en_1.html` → `5530`. Generated pages are clean (`rvhymns/`, `cards/`, `docs/`: 0 hits) — corruption is confined to the source document itself.
- **Repair path already in-repo:** [badchars.txt](https://github.com/sanskrit-lexicon/rvlinks/blob/gh-pages/badchars.txt) documents the mapping (`विश्वत॑\uE003` → `विश्वत॑ः`), and [prep_source.py `pass5`](https://github.com/sanskrit-lexicon/rvlinks/blob/gh-pages/prep_source.py) implements exactly this repair — a `redo.sh` regeneration + source refresh would clear it. Not auto-fixed: regenerating the published corpus is a data decision for MG.
- **GTD row:** [ZEB, Uprava GTD_NEXT_ACTIONS.md](https://github.com/gasyoun/Uprava/blob/main/GTD_NEXT_ACTIONS.md) (owner MG, `@DO`, Q2), landed on origin/main this run. Yesterday's report (12.12.2026) showed the mint command as text but the row was never actually filed — verified today (no `rvlinks` rows in either GTD hub) and filed now.
- **Severity:** HIGH — published corpus corruption (data integrity)

---

## MEDIUM

### M-1. Duplicate `class Verse` shadows the first; `init_verses()` produces wrong-attribute objects

- **Files:** [work/missing_translations.py line 52](https://github.com/sanskrit-lexicon/rvlinks/blob/5b70510eb0f2ab1285b66270c782a29da34a4c94/work/missing_translations.py#L52) and [line 124](https://github.com/sanskrit-lexicon/rvlinks/blob/5b70510eb0f2ab1285b66270c782a29da34a4c94/work/missing_translations.py#L124)
- **Bug:** two `Verse` definitions with different fields (`verselines` vs `tranlines`). At module exec the second **shadows** the first, so `init_verses()` ([line 57](https://github.com/sanskrit-lexicon/rvlinks/blob/5b70510eb0f2ab1285b66270c782a29da34a4c94/work/missing_translations.py#L57)) instantiates the `(verseid, tranlines)`-shaped class while passing `verselines` positionally — its objects expose `.tranlines`, never `.verselines`. Any future caller of `init_verses()` gets latent `AttributeError`s. The currently-used `Hymn`/`parse_verse` path is unaffected (it matches the second class intentionally).
- **Evidence (executed this session):** `grep -n "class Verse" work/missing_translations.py` → `52`, `124`
- **Severity:** MEDIUM — latent breakage via shadowing; report-only per ruling (needs deliberate consolidation, not a mechanical fix)

---

## LOW

### L-1. Negative-index wraparound in bad-char lookahead: `line[ix-1]` at `ix == 0`

- **Files:** [rvtest.py line 158](https://github.com/sanskrit-lexicon/rvlinks/blob/5b70510eb0f2ab1285b66270c782a29da34a4c94/rvtest.py#L158), [prep_source.py line 24](https://github.com/sanskrit-lexicon/rvlinks/blob/5b70510eb0f2ab1285b66270c782a29da34a4c94/prep_source.py#L24)
- **Bug:** if a bad char ever sat at position 0, `line[ix-1]` silently wraps to the LAST character; the `Unexpected char before bad visarga` message would name the wrong char before the fail-loud exit.
- **Evidence (executed this session):** `python3 -c "line='\ue003abc'; ix=0; print(repr(line[ix-1]))"` → `'c'`
- **Severity:** LOW — misleading diagnosis only; the exit still stops the run

### L-2. `glob.glob` order nondeterminism in `missing_translations.py`

- **File:** [work/missing_translations.py line 241](https://github.com/sanskrit-lexicon/rvlinks/blob/5b70510eb0f2ab1285b66270c782a29da34a4c94/work/missing_translations.py#L241)
- **Bug:** regenerated `work/missing_translations.txt` rows arrive in filesystem-dependent order. Live check this run: fresh output vs committed copy — **sorted-identical, order-differs** (fresh starts `rv09.052.01…`, committed starts `rv01.012.01…`); 956 rows both.
- **Severity:** LOW — reproducibility nit; `sorted(glob.glob(...))` would fix

### L-3. Comment/constant mismatch in `prep_source.py`

- **File:** [prep_source.py line 3](https://github.com/sanskrit-lexicon/rvlinks/blob/5b70510eb0f2ab1285b66270c782a29da34a4c94/prep_source.py#L3)
- **Bug:** the comment says "private-use char U+F003" but `57347` decimal is **U+E003**. The code constant is right; the doc is wrong.
- **Severity:** LOW — documentation

### L-4. Stale local branch hazard (local-only, not on origin)

- The shared clone sits on unpushed local branch `bughunt-12122026` (`2a590bc`) whose `make_hymns_01.py` is Python-2-only and diverges from `gh-pages` (`py_compile` → `SyntaxError: invalid syntax`, line 63 there; the `gh-pages` copy is already py3-clean, 195 lines with log/card wiring). A future session starting from the shared tree hunts the wrong surface — this run nearly did until re-basing all probes on `origin/gh-pages`.
- **Evidence (executed this session):** `python3 -m py_compile make_hymns_01.py` on the shared tree → SyntaxError; same file on `origin/gh-pages` → compile green.
- **Severity:** LOW — repo hygiene; deleting the stale local branch is MG's call, not done in this run

---

## Auto-Fix Actions (Phase 3)

Per MG ruling 26-09-2026 (HIGH code bugs fixed in this run, max 3 attempts):

| Finding | Action | Result |
|---|---|---|
| H-1 | Minimal 2-line fail-loud fix | ✅ PR [#14](https://github.com/sanskrit-lexicon/rvlinks/pull/14) merged (`124c906`) — 1 attempt, no revert |
| H-2 | NOT auto-fixed (published data repair = MG) | GTD row [ZEB](https://github.com/gasyoun/Uprava/blob/main/GTD_NEXT_ACTIONS.md) filed |
| M-1, L-1…L-4 | Report only, per ruling | no code edits |

**Fix verification:** `python3 -m py_compile work/missing_translations.py` green; anomaly fixture exits with a clear message and no traceback; full real-data rerun byte-identical to pre-fix (956 rows / 10,552 verses).

## What verified green (executed this session)

- `python3 -m py_compile`: `rvtest.py`, `make_hymns_01.py`, `prep_source.py`, `keep_griffith_fix.py`, `make_cards.py` — all green on `gh-pages` @ `5b70510`
- Full `work/missing_translations.py` run: exit 0 — 956 rows / 1028 hymn files / 10,552 verses (matches `work/readme.md`)
- Stamp census: all 10,552 stamps in `RV_sa-hn-ru-de-en_1.html` are 2-3-2 zero-padded → `init_hymns()` `versenum == '01'` hymn-boundary logic sound
- `make_cards.py` ↔ `make_hymns_01.py` contract: `para_first_line()` exists ([make_hymns_01.py line 90](https://github.com/sanskrit-lexicon/rvlinks/blob/5b70510eb0f2ab1285b66270c782a29da34a4c94/make_hymns_01.py#L90)); `cards/` (10 pilot PNGs) wired to the og:image emitter
- `dependabot/fetch-metadata@v3` exists upstream (live API probe) → workflow wiring valid
- Secret scan over py/sh/yaml/org sources: no committed credentials
- U+E003 confined to the source document: 0 hits in `rvhymns/` (1028 pages), `cards/`, `docs/`

---

**Report compiled by:** Nightly Bug Hunt automated process (GLM-5.3-Flash), for Dr. Mārcis Gasūns
**Date:** 2026-12-13
**Fix PR:** [#14](https://github.com/sanskrit-lexicon/rvlinks/pull/14) · **GTD residual:** row `ZEB` in [Uprava GTD_NEXT_ACTIONS.md](https://github.com/gasyoun/Uprava/blob/main/GTD_NEXT_ACTIONS.md)
