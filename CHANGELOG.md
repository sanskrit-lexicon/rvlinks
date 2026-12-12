# CHANGELOG

All notable changes to this project will be documented in this file.

## [BUGHUNT 2026-12-12]

- Nightly bug hunt of rvlinks repo — found and fixed Python 2/3 incompatibilities in `rvtest.py` and `missing_translations.py`; discovered data corruption (6372 U+E003 bad characters) in `RV_sa-hn-ru-de-en_1.html`; resolved 13 total findings (3 HIGH, 8 MEDIUM, 2 LOW)
- Python 2 `print` statements updated to Python 3 syntax across both scripts
- Report landed as `BUGHUNT-FINDINGS-rvlinks-12.12.2026.md`
