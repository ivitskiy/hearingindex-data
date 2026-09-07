# Hearing Index methodology

Frozen release: 2026-09-07. Schema version: v1. The source of truth is `data/raw/*`; `scripts/build_data.py` deterministically produces `data/build/*`. Empty inputs are not guessed or silently replaced.

The release contains 34 model rows. Twenty-five have a canonical product-card SoundScore. Twenty-two have both that score and a comparable verified brand-pair price; 18 of those rows are dominated. Evidence tiers T1/T2/T3/T4/T5 contain 1/12/5/16/0 rows. Five rows carry a wind-down status.

## Versioned metrics

### M1_dominance/v1

The canonical score is the number captured by `(\d\.\d)HearAdvisor SoundScore` in the frozen product-card file `data/raw/snapshots/card-<model_id>-2026-09-07.md`. The grade is captured by `HearAdvisor SoundScoreGrade ([A-F][+-]?)`. The build publishes this value as `soundscore_hearadvisor`, preserves the former CSV value as `soundscore_v0_csv` for audit only, and labels the canonical method and source page explicitly.

A row is eligible only when its canonical product-card SoundScore and brand-pair price are non-null and `verified=true`. Product B dominates product A when `price(B) <= price(A)` and canonical `SoundScore(B) >= SoundScore(A)`, with at least one strict inequality. The selected dominator is the cheapest eligible dominator; ties use the higher canonical SoundScore and then lexical model ID. `gap_usd = price(A) - price(B)`. Missing scores, missing prices, and unverified prices are not comparable, not losses. In particular, the JVC EH-Z1500 list price remains visible with an unverified-brand-page flag but is excluded from M1.

The leaderboard is a cross-check only because the frozen page shows its top 10 rows rather than the full catalog. Its overall number and its Initial/Tuned values are retained as informational fields. Initial and Tuned are sub-metrics shown on the leaderboard; they do not replace the product-card headline SoundScore. `soundscore_consistent` reports whether the card and leaderboard values differ by no more than 0.05 when both exist and never controls eligibility.

### M2_evidence_tier/v1

- T1: De Novo with an own clinical study.
- T2: 510(k) with an own clinical study.
- T3: 510(k) relying on predicate clinical evidence.
- T4: no mapped K-number and a documented QUF/QUG 510(k)-exempt route.
- T5: unresolved mapping, missing joined submission, or missing/none trace confidence without an explicit joined submission where the code implies premarket review.

T5 means that the frozen mapping is unresolved; it does not assert that a submission does not exist.

### M3_risk_flags/v1

Continuity is RED for wind-down, dead, assignment-for-benefit-of-creditors, administration, or discontinued status; GREEN when known otherwise; and GRAY when unknown. Software is RED when update age is greater than 730 days, or greater than 365 days with rating below 3.0. Software is AMBER when update age is greater than 180 and at most 365 days, when rating is below 2.5 with at least 30 ratings, or when an applicable app is not found. It is GREEN otherwise and GRAY when not applicable. Rating rules require at least 30 ratings.

`red_flags_count` counts RED continuity and software components. `merged_light` uses RED > AMBER > GRAY > GREEN priority. The safety component is a MAUDE brand-name-query count and never a rate.

### M4_tco/v1

`low = brand_pair_price + 36 × required_monthly_subscription + charger_when_excluded_and_priced`.

`high = low + 3 × (annual_domes + annual_wax_guards + annual_batteries) + 3 × optional_annual_care_plan`.

Unknown batteries for a non-rechargeable model use the documented 36.4 USD/year assumption. Class A requires all nine ownership disclosures: return window, warranty, optional care plan, domes, wax guards, batteries, charger, subscription, and professional fitting. Class B requires at least one disclosed cost beyond price. Class C is price-only and uses `high = price × 1.21`, marked `imputed_median_uplift`. Unknown optional components are not silently added to class B. `tco_per_point = low / SoundScore` when both inputs exist. `usage_assumed` remains visible where the frozen note identifies an annual-use assumption.

### M5_price_history/v1

The snapshot count includes non-null current and retained Wayback observations. Minimum and maximum span those observations; current is the chronologically latest retained observation. Archive observations are noisy inputs and do not create editorial claims. All extracted Jabra values below 200 USD are excluded as known parser noise.

### M7_disclosure_completeness/v1

The metric is the non-null count across nine ownership fields divided by 9. The fields are return window, warranty, optional care plan, domes, wax guards, batteries, charger, subscription, and professional fitting. No semantic zero-fill is used.

### M8_orphan_risk/v1

The value is true when `app_required_for_daily_use` is true and either continuity or software is RED. Daily app use is true for non-Apple self-fitting rows with an app. Apple Hearing Aid Feature is not applicable. Other unresolved rows remain unknown.

### M9_return_vs_support/v1

`return_vs_support_gap_days = support_end_date - (build_date + return_window_days)` in calendar days. The frozen status data uses Eargo support through 2026-09-15, Lexie app shutdown on 2026-10-08, and Lexie support through 2026-10-22.

## Null rules

- A missing product-card file or a card without the canonical regex match: `parser_failed`, unless the frozen page says the product was not tested, in which case `not_scored_by_lab`.
- Empty legacy SoundScore and HearingTracker fields: `not_scored_by_lab`.
- Empty K-number with a documented QUF/QUG exempt route: `no_premarket_submission_required`.
- Other missing submissions: `not_found_after_search`.
- Empty retail-channel or absent brand prices: `pending_snapshot`.
- Empty ownership disclosures: `not_published_by_brand`.
- Non-applicable app, dominance, support, and stale-after fields: `not_applicable`.
- Brand proxy used where model data is unavailable: `model_level_unavailable_brand_proxy_used`.
- A parser observation without a reliable value: `parser_failed`.
- Other unresolved official or evidence fields: `not_found_after_search`.

Every non-null cell contains a deterministic `claim_id`, `source_url`, `source_date`, and precision class. A non-null value without a source URL must explicitly set `provenance_missing`; it is not silently treated as sourced.

## Known limitations

- MAUDE values are brand-name-query event counts using a hearing-aid generic-name filter. They are not incident rates or model-level safety comparisons.
- Wayback price extraction is noisy. Jabra values below 200 USD are excluded as parser noise; retained archive values still do not support editorial claims.
- A medium `k_map_confidence` is a platform or model-family mapping, not proof that every marketed model is identical to the cleared device.
- Sony CRE-C10, CRE-C20, and CRE-E10 are marked discontinued in the frozen input. The April 2026 context is not converted into a more precise model-level discontinuation date.
- The LXE status records Eargo support through 2026-09-15, Lexie app shutdown on 2026-10-08, and Lexie support through 2026-10-22. Some brand-status source URLs are missing from the W0 provenance table and remain labeled missing.
- App status is a frozen App Store snapshot dated 2026-09-07. Days-since-update is evaluated against that date, not the reader's current date.
- T5 is an unresolved regulatory mapping tier, not evidence that a submission does not exist.
- Nine public layers run from A through I. Affiliate and unmapped transport layers are non-editorial extensions.

## Determinism and precision

Raw files are frozen observations. Build scripts do not fetch or infer replacements. A false `subscription_required` contributes zero required subscription cost without filling a missing raw subscription-price cell. An included charger contributes zero incremental charger cost; missing optional costs remain unknown. Sorting and tie-breaking are lexical and deterministic.

Precision classes are P1 official, P2 platform, P3 brand page, P4 cited laboratory, P5 computed, and P6 archive. Cited SoundScore values remain third-party numbers with their source URL and snapshot date; no first-party performance measurement is implied.
