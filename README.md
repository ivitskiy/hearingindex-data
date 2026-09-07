# Hearing Index — open dataset (US OTC hearing aids)

34 over-the-counter hearing aids sold in the US, across 9 public data layers with cell-level provenance (source URL + retrieval date): cited lab score (HearAdvisor SoundScore, product-card snapshot 2026-09-07), FDA evidence tiers from 510(k)/De Novo files, declared electroacoustics (ANSI S3.22), registrant/OEM trace (openFDA UDI/listing, FCC), MAUDE counts (counts, not rates), peer-reviewed studies, brand risk (App Store health, corporate status), 3-year ownership cost ranges, price history.

- Site & methodology: https://hearingindex.com/methodology
- Files: `models.csv` / `models.json` (34 rows), `layers/*.csv`, `provenance.csv` (one row per cited value), `claims.json`, `dictionary.json`, `release-manifest.json`.
- License: Hearing Index fields (tiers, TCO ranges, flags, provenance, price history) — CC BY 4.0, attribution "Hearing Index, Elanvale Ltd, release 2026-09-07". Cited third-party values (e.g., HearAdvisor SoundScore) are quoted with source and date and are NOT licensed by Hearing Index.
- Corrections: https://hearingindex.com/corrections — published beside the claim within 72 h.
