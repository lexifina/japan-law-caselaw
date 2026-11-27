# Reproduce

Source: https://www.courts.go.jp/hanrei/search1/index.html (and search2..7 per court type), filtered by judgment era-year, then month/day when a window holds 1,990 or more results; full text from https://www.courts.go.jp/assets/hanrei/hanrei-pdf-<id>.pdf (text layer, no OCR).

Pace: one request per second. Excluded by case name/number keyword: family, juvenile, sexual offences, child welfare. PDFs without a text layer are held. Runner: scripts/japan-law/caselaw/runner.py in the lexifina repo.
