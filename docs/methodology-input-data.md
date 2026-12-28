# CTI — input data reference

Companion reference to `/methodology` (served by `apps/web/app/methodology/page.tsx`).
The `/methodology` page carries the regulatory publication (classification, hierarchy
summary, stated limitation). This document is the file-paths-and-function-names audit
map an auditor or licensee can walk from the published hierarchy down to the code
that implements each stage.

**Status — 2026-12-28:** this document is **paired with a pending proposal**
([`docs/research/proposals/2026-12-28-methodology-p7-p8-self-classification.md`](research/proposals/2026-12-28-methodology-p7-p8-self-classification.md))
that proposes to publish the classification and the hierarchy on `/methodology`.
Until that proposal is approved and the page edit lands, the hierarchy below
describes the ingestion cascade **as already implemented in code** since v1.0
took effect on 2026-04-29 — it is not yet published on `/methodology`. The
stage definitions, file paths, and expert-judgment-exclusion claims below are
accurate for the live code regardless of the proposal's outcome; what the
proposal changes is whether they are *published* in the regulatory sense (BMR
Art 11(3)(d)).

**Document class:** reference doc. Not a methodology constant. Updated when file
paths move; the `/methodology` page text is not updated when file paths move.

**See also:**
- [`/methodology`](../apps/web/app/methodology/page.tsx) — published spec.
- [`docs/research/notes/2026-05-12-listings-vs-transactions-iosco-p7.md`](research/notes/2026-05-12-listings-vs-transactions-iosco-p7.md)
  — the research note that established the regulatory shape.
- [`docs/research/gaps/iosco-principles.md`](research/gaps/iosco-principles.md)
  — IOSCO gap matrix, rows P7 and P8.
- [`docs/research/proposals/2026-12-28-methodology-p7-p8-self-classification.md`](research/proposals/2026-12-28-methodology-p7-p8-self-classification.md)
  — the proposal that introduced this doc.

---

## 1. Classification

CTI is a **published-quote benchmark**. Its inputs are firm executable on-demand list
prices captured directly from provider endpoints. On-demand cloud compute has no
public consolidated transaction tape, so the primary input class today is
executable quotes — categorically closer to *committed quotes* under EU BMR
Article 11(1)(c) than to indicative submissions. The underlying cash market is
genuine, arms-length and competitive.

See the companion research note for the regulatory analysis of why this
classification is defensible under IOSCO FR07/13 Principle 7 and EU BMR Article 11.

## 2. Per-stage hierarchy

Each stage below is numbered as it appears on the published `/methodology` page.
A stage is "part of the published-number path" if a change to it would alter any
value written to `index_values_daily.vwap`.

### Stage 1 — Observed transactions (preferred, not yet available)

- **Schema:** `invoice_observations` (migration `packages/db/migrations/011_pivot_v2_schema.sql`).
  Columns include `provider_id`, `gpu_model_id`, `effective_price_per_hour_usd`,
  `customer_spend_band`, `contract_type`, `captured_at`.
- **Ingest:** not yet implemented. Target workstream: REFRAME_v2 variable 8 ("behavioral pricing").
- **Published-number path:** not today; table is empty.
- **Rejection log:** n/a until ingest exists.
- **When live, priority:** top of the hierarchy, consistent with BMR Art 11(1)(c) and ESMA Q&A ranking (contributor observations of third-party transactions first).
- **Retention policy:** inherits the 5-year IOSCO floor (see gap-matrix row P15).

### Stage 2 — Firm executable list prices (current primary input)

- **Schema:** `price_snapshots` (migrations `001_initial.sql` onward). Columns include
  `provider_id`, `gpu_model_id`, `price_per_hour_usd`, `num_gpus`, `captured_at`,
  `is_outlier`, `provider_reliability_score`.
- **Ingest:** three TS-native Inngest functions in `apps/workers/src/functions/scrapers.ts`:
  - `scrape-vast` — Vast.ai REST API.
  - `scrape-runpod` — RunPod GraphQL POST.
  - `scrape-lambda_labs` — regex on the marketing page HTML at `lambda.ai/service/gpu-cloud`.
  Cron: every 5 minutes. Retries: Inngest default exponential backoff. Dead-letter:
  `scraper_run_failed` event emitted after persistent failure.
- **Schema validation:** Zod schemas per scraper reject malformed rows at the boundary.
  Rejected rows do **not** reach `price_snapshots`.
- **Published-number path:** yes. This is today's source of truth for every
  `index_values_daily.vwap` row.
- **Rejection log:** `system_events` type `scraper_run_failed` (persistent) and
  per-batch Inngest step failures.
- **Retention policy:** permanent. `price_snapshots` has no deletion job; RLS on all
  internal tables since migration 010.
- **Priority within the hierarchy:** second, below Stage 1 once Stage 1 is live.
  Today: primary input in practice.

### Stage 3 — Normalisation layer

- **Rule → alias → fuzzy path:** `core/normalizer.py` in `apps/scrapers/`, per the
  decision "Synchronous fast-path normalization in Python" in `docs/decisions.md`.
  Unknown strings fall through to `unmatched_listings`.
- **Claude batch path:** `apps/workers/src/functions/content.ts` and
  `apps/workers/src/functions/normalize.ts`. Hourly cron on `unmatched_listings`.
  Uses `packages/llm` wrapper. Model: `claude-sonnet-4-6`.
- **Confidence gates:**
  - `≥ 0.95` → auto-resolves. Becomes a `normalization_rule` row and back-fills
    affected `price_snapshots`. **Enters the published-number path immediately.**
  - `0.70 – 0.95` → queued at `/admin/unmatched`. Requires explicit human approval
    (one-click) **before** the backing snapshots enter the published-number path.
  - `< 0.70` → rejected. Not used. Listed as unresolved in `unmatched_listings`.
- **Expert-judgment on published numbers:** none. Human approval is a routing
  decision on the normalization *rule* (does string X mean GPU Y?), not on the
  numerical value of any offer or published index.
- **Published-number path:** yes. A normalization rule rewrites the `gpu_model_id`
  of matched snapshots; the price is unchanged.
- **Rejection log:** `unmatched_listings` rows remain visible with their last
  assessment timestamp.
- **Retention policy:** permanent.

### Stage 4 — Outlier filter (MAD-3σ)

- **Implementation:** `apps/workers/src/functions/outlier-detector.ts`
  (the hard-limit file; changes require a methodology-class proposal).
- **Rule:** an offer `i` with price `p_i` is flagged `is_outlier=true` if
  `|p_i − median(P_g)| > 3 · MAD(P_g)`, where `P_g` is the set of prices for the
  same `gpu_model` in the trailing one-hour window.
- **Cron:** every 15 minutes.
- **Published-number path:** yes. `is_outlier=true` rows are excluded from the
  eligible set used by the index calculator.
- **Rejection log:** `is_outlier` flag retained on every row; `provider_quality_degraded`
  events emitted when per-provider outlier ratio crosses 30% (reliability decay path).
- **Retention policy:** permanent; flag is in the row, not a separate table.

### Stage 5 — Eligibility floor

- **Implementation:** `apps/workers/src/functions/index-calculator.ts`
  (hard-limit file). Filter clause `provider_reliability_score >= 0.5`
  (`PUBLISHED_METHODOLOGY.reliabilityFloor`).
- **Reliability decay:** deterministic, no human override. Decays on outlier
  ratio > 30% in the trailing window; recovers after 7 days of stable readings.
  Code path: `apps/workers/src/functions/reliability.ts` (if present) or inline
  in `outlier-detector.ts`.
- **Published-number path:** yes.
- **Rejection log:** filtered-out rows remain in `price_snapshots`; they are
  simply not read into the eligible set. `provider_quality_degraded` events
  record each decay.
- **Retention policy:** permanent.

### Stage 6 — Quorum

- **Implementation:** `apps/workers/src/functions/index-calculator.ts`
  (hard-limit file). Clause `|E_t| >= 5` (`PUBLISHED_METHODOLOGY.minObservations`).
- **Rule:** if fewer than 5 eligible offers survive stages 1–5 for an index on
  day *t*, **no row is written** to `index_values_daily` for that index on that
  day. We never extrapolate, carry forward, or fall back to a different formula.
- **Published-number path:** yes — and the only stage that can cause no number
  to be published at all.
- **Rejection log:** `index_value_skipped` event in `system_events`, with the
  index slug and the observation count that triggered the skip.
- **Retention policy:** permanent.

### Stage 7 — Filtered VWAP (the published-number step)

- **Implementation:** `methodologies.filtered_vwap` in
  `packages/shared/src/methodology.ts` (hard-limit file). Called by
  `apps/workers/src/functions/index-calculator.ts` once per index per day.
- **Formula:** `Σ(p_i · q_i) / Σ q_i` over the surviving eligible set, where
  `q_i = num_gpus` of offer `i`. (The filtered VWAP function first re-computes
  MAD-3σ on the already-filtered prices; the double-filter is harmless and
  documented.)
- **Published-number path:** yes. This stage, and this stage alone, **generates**
  the number written to `index_values_daily.vwap`.
- **Version stamp:** every row writes `methodology_used`, `methodology_version`
  (`v1.0`), `methodology_locked` (true since 2026-04-29), and
  `contributing_provider_ids`.
- **Retention policy:** permanent.

## 3. Explicit expert-judgment exclusion zones

No stage of the **published-number path** admits expert judgment. Specifically:

| Stage | Could judgment enter? | Why it doesn't |
|---|---|---|
| 2 (Firm list prices) | Could scrapers "clean" obviously-wrong prices? | No. Zod validates structure; MAD-3σ handles statistical outliers; no code path adjusts a scraped price value by hand. |
| 3 (Normalisation) | Could Claude "decide" what a GPU string means and enter the number? | Only above 0.95 confidence (auto, deterministic threshold). Between 0.70–0.95 a human must approve the *rule* before the number includes the affected snapshots. The human decision is a routing decision on the rule, not a numerical adjustment. |
| 4 (Outlier filter) | Could someone override `is_outlier`? | The outlier detector writes the flag; no code path edits it post-hoc. Changing the threshold is a methodology-class change requiring a proposal. |
| 5 (Eligibility) | Could a provider be manually re-whitelisted? | `reliability_score` has no manual override. Decay and recovery are deterministic. |
| 6 (Quorum) | Could the index calculator publish anyway on a thin day? | No. The skip is unconditional; the event is logged; the only way to publish on a thin day is to change the quorum constant (methodology-class). |
| 7 (Filtered VWAP) | Could the number be adjusted after calculation? | No. The row is written with the computed value; `index_values_daily` has no update path exposed to the service role. |

This is a **stricter posture than any PRA benchmark**, and it is deliberate: it
is what makes the methodology legally defensible as a settlement reference.

## 4. Cross-references

- IOSCO FR07/13 — Principle 6 (Benchmark Design), Principle 7 (Data Sufficiency),
  Principle 8 (Hierarchy of Data Inputs), Principle 11 (Content of the
  Methodology), Principle 15 (Internal Controls over Data Collection).
- EU BMR (Regulation (EU) 2016/1011):
  - Article 3(1)(14) — definition of input data (includes committed quotes).
  - Article 11(1)(a) — "shall be sufficient to represent accurately and reliably
    the market or economic reality that the benchmark is intended to measure".
  - Article 11(1)(c) — "the input data shall be transaction data, if available
    and appropriate; if transaction data is not sufficient or is not appropriate
    … input data which is not transaction data may be used, including estimated
    prices, quotes and committed quotes, or other values".
  - Article 11(3)(d) — obligation to publish guidelines on types, priority and
    expert-judgment use of input data. Section A on `/methodology` is this
    publication; this document is its codebase map.

- Internal:
  - `apps/web/app/methodology/page.tsx` — published spec.
  - `packages/shared/src/methodology.ts` — `PUBLISHED_METHODOLOGY` + `filtered_vwap`.
  - `apps/workers/src/functions/index-calculator.ts` — index calculator.
  - `apps/workers/src/functions/outlier-detector.ts` — outlier detector.
  - `apps/workers/src/functions/methodology.test.ts` — the lock test.
  - `packages/db/migrations/009_methodology_v1.sql` — `methodology_versions`,
    `methodology_changes`.
  - `packages/db/migrations/011_pivot_v2_schema.sql` — `invoice_observations`,
    `provider_compliance`, `throughput_benchmarks`, `forward_curves`.

## 5. Reconciliation plan (once Stage 1 is live)

When `invoice_observations` ingest ships (Track B of the companion research note),
this document will add a Section 6 pointing at the periodic reconciliation
report. The report will compare, by GPU model and spend band, CTI's published
list-price number against the median observed effective price from the trailing
90 days of invoice observations. It is a *governance* artifact — it does **not**
change the locked formula.

The Index Committee will review the reconciliation at its quarterly cadence
(gap-matrix row P10). If the published list-price number consistently and
materially diverges from observed effective prices, a methodology-class proposal
to admit transaction data as a weighted input class above listings becomes the
next natural step — with its own 30-day public notice and backtest.

Until that ingest is live, Stage 1 is a documented but inactive tier of the
hierarchy.
