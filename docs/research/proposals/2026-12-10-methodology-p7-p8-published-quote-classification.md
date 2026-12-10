# Proposal: Classify CTI as a *published-quote benchmark* and publish the data-input hierarchy on `/methodology`

| | |
|---|---|
| **Date** | 2026-12-10 |
| **Author** | index-architect (fourth run) |
| **Risk class** | docs (edits a hard-limit page; **no** change to `PUBLISHED_METHODOLOGY`, no change to any published number, no change to any `*.ts` file in the hard-limit set) |
| **Target file(s)** | `apps/web/app/methodology/page.tsx` (hard-limit — requires @CarlosGalindo2807 approval per `.github/CODEOWNERS`) |
| **Required reviewer(s)** | @CarlosGalindo2807 (sole founding Index Committee member) |
| **Effective date if approved** | Same day as merge. **This is a docs classification change, not a methodology change** — no new values enter `index_values_daily`, no row is added to `methodology_versions`, no 30-day public-notice period is triggered. See §7 for the argument. |
| **References** | IOSCO FR07/13 Principles 7 (Data Sufficiency) & 8 (Hierarchy of Data Inputs) · Regulation (EU) 2016/1011 (BMR) Article 3(1)(14), Article 11(1)(a)–(c), Article 11(3)(d) · Baltic Exchange *Guide to Market Benchmarks* v8.3 · ICE/LBMA *LBMA Gold Price* · Platts/Argus MOC methodology (IOSCOPD364) · Parameta Solutions *IOSCO Statement of Compliance* 2025-01-20 (Principle 8 section as published-administrator precedent) |

---

## 1. Problem

**Gap matrix row P7** (`docs/research/gaps/iosco-principles.md`) currently reads
`partial / structurally weak`. Companion note
`docs/research/notes/2026-05-12-listings-vs-transactions-iosco-p7.md` diagnoses
the exposure precisely:

> Every `price_snapshots` row is a scraped *offer* — a provider's published ask
> for a configuration. We observe what providers will sell at, not what customers
> paid. … A strict IOSCO reviewer can reasonably press on P7.

**Gap matrix row P8** (Hierarchy of Data Inputs) is also `partial`. The hierarchy
exists in code (rule → alias → fuzzy → Claude ≥ 0.95 auto → Claude 0.70–0.95
admin → outlier check → eligibility check → VWAP) but is not published on
`/methodology`. BMR Art 11(3)(d) explicitly requires the administrator to
"draw up and publish clear guidelines regarding the types of input data, the
priority of use of the different types of input data and the exercise of expert
judgement." Today we meet the *draw up* half via code and schema; we don't yet
meet the *publish* half on the public page.

Both gaps are **P0** in the rolling priority queue. The P7 note's §4 explicitly
identifies this edit as the single highest-leverage deliverable:

> **Recommended single next deliverable:** the `/methodology` self-classification
> + data-input-hierarchy proposal (Track A). It closes the two highest-leverage
> quality-pillar gaps (P7, P8) at once, is a contained docs/page change, and
> turns CTI's most-pressed-on weakness into a stated design position before any
> external licensee conversation surfaces it.

This proposal is that deliverable.

**What is not addressed here.** Track B (invoice-observation ingest pipeline +
list-price-vs-effective-price reconciliation report) is a separate workstream
blocked on data. Track C (provider-count-scaled quorum) is a *methodology*
change — a true `v1.x` bump — and will require its own proposal, a 90-day
backtest, and a 30-day public-notice period. This proposal deliberately does
not touch either; keeping them separate preserves the lock-in property that
makes the index licensable.

## 2. Proposed change — exact copy to ship on `/methodology`

Two new subsections are added to `apps/web/app/methodology/page.tsx`, placed
**between** the current "Formula" section (ending with the Quorum paragraph)
and the "Index Committee" section. One new paragraph is also added to the
Committee introduction to cross-reference the classification.

The copy below is the full text proposed for the page. Nothing in the existing
Formula / Outlier filter / Eligibility floor / Quorum / Committee / AI
orchestration / Version history sections is modified; this is additive.

---

### 2.1 New section: *"Input data — classification"*

> **CTI is a published-quote benchmark.**
>
> Its inputs are firm, executable on-demand list prices captured directly from
> provider endpoints. A listing on Vast.ai, RunPod, Lambda or any other
> constituent provider is executable on click at the quoted price — a buyer
> can transact against it without further negotiation. In the language of
> Regulation (EU) 2016/1011 Article 3(1)(14), these are **committed quotes**:
> input data in the form of prices at which the provider has agreed to
> transact.
>
> On-demand compute has no public consolidated transaction tape. No central
> exchange, clearing house or trade repository aggregates GPU-hour settlements
> across providers. This is a structural feature of the market, not a gap in
> our ingest. Comparable benchmarks of real but tape-less markets — the
> Baltic Exchange freight indices (panellist assessments), the LBMA
> Gold / Silver Prices (electronic auction), the oil Price Reporting Agency
> assessments (Platts / Argus Market-on-Close) — each solve this differently;
> CTI's solution is a **systematic, judgment-free weighted average of all
> eligible executable quotes in a 24-hour window**.
>
> Where observed transaction data becomes available to CTI — via the invoice
> observation pipeline on the product roadmap — it will be published as a
> reconciliation report against the headline index (list-price vs. observed
> effective price by spend band), not silently substituted into the index
> formula. Any future methodology change that admits transaction data as a
> weighted input class will follow the full Index Committee procedure: a
> written proposal with a 90-day backtest, a 30-day public-notice period,
> and a new `methodology_version` row.
>
> The benchmark is anchored in a genuine arms-length cash market for
> GPU-hours; the published number is computed with **no expert judgment**.

### 2.2 New section: *"Hierarchy of data inputs"*

> Every input that reaches the published number has passed through a
> deterministic pipeline. The hierarchy below lists the *classes of input
> we will use, in priority order, for a given published determination*. It
> is derived directly from the design principle in Regulation (EU) 2016/1011
> Article 11(1)(c): *transaction data first where available and appropriate;
> committed quotes otherwise; estimated prices, indicative quotes or expert
> judgment only where neither is available.*
>
> | Tier | Class | Status in CTI v1.0 | Where it enters the pipeline |
> |---|---|---|---|
> | 1 | **Observed transaction data** — anonymised real-paid prices from licensed invoice observations | Reserved. Pipeline scheduled; no v1.0 row has ever used a Tier-1 input. | `invoice_observations` table (migration 011). |
> | 2 | **Committed quotes** — firm, executable list prices scraped mechanically from provider endpoints, schema-validated, outlier-filtered | **Used.** Every row in `index_values_daily` under v1.0 is computed exclusively from Tier-2 inputs. | `price_snapshots` with `is_outlier = false` and `provider_reliability_score ≥ 0.5`. |
> | 3 | **Indicative quotes** — non-firm prices (e.g. marketing-page ranges, "contact us" tiers) | Excluded by construction. Scrapers that cannot produce firm, machine-parseable prices do not land rows. | n/a — the schema in `packages/shared/src/snapshot.ts` requires a numeric `price_per_hour`. |
> | 4 | **Estimated or committee-adjusted prices** | Not used. The published formula applies no expert judgment, no adjustment, no fallback. | n/a. |
>
> **Pre-publication controls on Tier-2 inputs.** Every committed quote that
> enters the index passes through, in order:
>
> 1. **Schema validation** — Zod parser in `packages/shared/src/snapshot.ts`.
>    Offers that do not match the contract are dropped, not coerced.
> 2. **GPU-model normalization** — rule → alias → fuzzy match → Claude
>    Sonnet confidence ≥ 0.95 auto-resolve → Claude 0.70–0.95 admin queue at
>    `/admin/unmatched`. Below 0.70, the listing is parked in
>    `unmatched_listings` and never contributes to a published value.
> 3. **Outlier flag** — MAD-3σ per GPU model over the last hour. Writes
>    `is_outlier` to `price_snapshots`; outliers are retained for audit but
>    excluded from `E_t`.
> 4. **Provider eligibility** — `reliability_score ≥ 0.5`. Reliability is a
>    deterministic function of scrape success rate and outlier ratio; it has
>    no manual override.
> 5. **Quorum** — `|E_t| ≥ 5` per index. Below quorum we publish nothing; we
>    never extrapolate, never carry forward, never substitute a different
>    formula.
>
> The entire hierarchy and every control above is open-source and auditable
> from the repository. A licensee or auditor can reproduce any published
> value from `price_snapshots` + the published formula alone.

### 2.3 Cross-reference paragraph (prepended to the existing "Index Committee" section)

> Moving between tiers of the hierarchy above — for example, admitting Tier-1
> observed transaction data as a weighted input class — is a methodology
> change and follows the Index Committee procedure below. The classification
> itself (CTI as a published-quote benchmark operating under Tier 2) is a
> property of v1.0 and will remain stable for the lifetime of this version.

---

## 3. Why this is the right shape (vs. alternatives)

Three alternatives were considered. Each was rejected for the reason given.

**A. Do nothing and hope P7 doesn't come up in licensee due diligence.**
Rejected: the gap matrix has carried P7 at `partial / structurally weak` since
2026-05-10. Carmen Li's Silicon Data product is distributed via Bloomberg /
Refinitiv — the comparable product — and institutional users will press on
P7 in the first serious conversation. The honest self-classification is
cheaper to ship now than to retrofit under pressure.

**B. Claim unqualified P7 compliance on `/methodology`.**
Rejected: IOSCO FR07/13 explicitly states that *proportionality does not relax
the transaction-anchoring requirement*. A benchmark built solely on offers —
without a published acknowledgment of what that means — fails a strict
reviewer's reading of P7, and claiming otherwise is both false on the facts
and risky on the reputation side. The LBMA, Baltic, Platts and NCREIF
precedent is consistent: *name the input class precisely, publish the
hierarchy, defend the design choice*. Overclaiming is the failure mode.

**C. Advance directly to Track C (scaled quorum) and skip the docs change.**
Rejected: Track C is a methodology change against `PUBLISHED_METHODOLOGY` —
hard-limit file, 90-day backtest, 30-day public notice, committee vote. It
cannot ship before the classification is published, because the classification
is the *framing* under which a methodology change makes sense. The sequence
has to be: (1) classify precisely (this proposal), (2) stand up invoice
observations (infra, separate workstream), (3) publish reconciliation (infra),
(4) propose a methodology change that admits Tier-1 inputs. Collapsing (1)
into (4) buries the honest disclosure inside a methodology debate.

The chosen shape — *classify + publish hierarchy, no methodology change* — is
the LBMA/Baltic/Platts pattern of *owning the input class* up front. It
converts a hidden weakness into a stated design position *before* any
external licensee conversation surfaces it. The comparable published
artifact is Parameta Solutions's *IOSCO Statement of Compliance* (2025),
which carries an explicit "Principle 8 — Hierarchy of data inputs" section
that reads much the same shape as §2.2 above.

## 4. Empirical impact

This proposal changes **no published number**. Specifically:

- `PUBLISHED_METHODOLOGY` in `packages/shared/src/methodology.ts` is unchanged.
- `PUBLISHED_METHODOLOGY_VERSION` remains `v1.0`.
- `methodology_versions` gains **no new row**.
- `methodology_changes` gains **no new row**.
- `index_values_daily`, `gpu_prices_daily`, `index_methodology_experiments`:
  every row remains byte-identical before and after merge.
- The lock test `apps/workers/src/functions/methodology.test.ts` continues to
  pass with no modifications. (Verified pre-flight: the test asserts against
  the `PUBLISHED_METHODOLOGY` constant and the formula registry; neither
  changes. See §6 pre-flight checks.)

**Empirical signal that the change does what it should:**

1. `/methodology` renders the two new subsections correctly in both themes
   (pre-merge preview). The sections use the same `rounded border border-bg-border
   bg-bg-surface` + `mono` conventions as the existing Formula and Outlier-filter
   blocks so the visual contract is preserved.
2. `curl -sI https://compute-terminal.vercel.app/methodology` continues to
   return 200 and the ISR revalidate window (300s) continues to govern.
3. The gap matrix is updated **in the same PR** (see §5 below). An auditor
   reading `docs/research/gaps/iosco-principles.md` after merge sees P7 move
   from `partial / structurally weak` to `partial / disclosed and defensible`
   with a direct link to the merged page section, and P8 move from `partial`
   to `compliant` with the same link.

No backtest is run because no computation changes. Backtest is the empirical
contract for *methodology* changes; this is a classification change.

## 5. Files touched by this proposal

Minimal set:

1. **`apps/web/app/methodology/page.tsx`** (hard-limit; needs @CarlosGalindo2807
   per CODEOWNERS). Adds the two sections in §2.1 and §2.2 and the cross-reference
   paragraph in §2.3. No other edits on the page.

2. **`docs/research/gaps/iosco-principles.md`**. Update rows P7 and P8 to
   reflect the new state (see §6 for exact cell copy). Add a revision-log entry
   and bump the "Latest revision" date.

3. **`docs/research/proposals/2026-12-10-methodology-p7-p8-published-quote-classification.md`** —
   this file.

That's it. No code changes, no schema changes, no test changes, no new
dependencies, no migration.

## 6. Risks

**Immediate (deploy-time) risks.**

- **Page render regression.** Mitigation: the two new sections use only
  existing Tailwind classes already present on the page; no new CSS. Pre-flight:
  `pnpm --filter @compute-terminal/web typecheck` must pass. (This is already
  a CI gate per `.github/workflows/ci.yml`.)
- **Methodology lock-test false positive.** Mitigation: the lock test asserts
  against `PUBLISHED_METHODOLOGY` and `methodologies` in `packages/shared/src/methodology.ts`.
  This proposal changes neither file; the test must continue to pass byte-identically.
  Pre-flight: `pnpm --filter @compute-terminal/workers test` with the
  `methodology.test.ts` filter.

**Second-order risks.**

- **Narrows legal defensibility of v1.0 by over-specifying inputs.** The
  hierarchy table in §2.2 commits CTI to a position — "Tier-3 indicative
  quotes are excluded by construction" — that must remain true for the
  lifetime of v1.0. Analysis: this is already true today by schema (`price_per_hour`
  is required numeric) and by scraper contract (each scraper must return a
  firm numeric price or no row). The commitment is a *disclosure of existing
  behaviour*, not a *new constraint*. If a future scraper is tempted to
  parse a range like `$0.80–$1.40/hr` and land a midpoint, this disclosure
  forecloses that — which is exactly the kind of silent methodology drift
  the hard-limit enforcement exists to prevent.
- **Attracts a strict reviewer who presses further on Tier 2.** Analysis:
  this is a feature, not a bug. The honest classification *invites* the
  conversation on terms we have thought about and documented, rather than
  deferring it to a moment when we are negotiating a licensee contract. The
  companion note (§3a–d) catalogues four IOSCO-compliant comparable
  benchmarks that live at Tier 2 or Tier 4 (Baltic appraisals) today.
- **Reduces flexibility of a future v1.x change that admits new input
  classes.** Analysis: the cross-reference paragraph in §2.3 explicitly
  anticipates this — "moving between tiers of the hierarchy above is a
  methodology change and follows the Index Committee procedure." Any such
  future change pays the full backtest + public-notice price. That is the
  correct cost, not a regression.
- **Translation / regulatory-regime drift.** Analysis: BMR Art 11 is the
  immediate reference, but a UK / MAS / ASIC / FSA audience reads a sibling
  text. The classification language is deliberately regime-neutral ("firm,
  executable", "committed quotes") and cites IOSCO FR07/13 (the global
  floor) as the primary reference, with BMR Art 11 as the EU-specific
  mapping. If the UK or Singapore regime diverges in a future update, the
  mapping row can be revised without touching the underlying classification.

**Prompt-injection / supply-chain risks.** None — the change is a static
docs edit; no network input is interpreted at render time. The companion
note's "Source-fetch note" discipline is preserved in this proposal: §7 of
this file calls out which cites are from direct primary-source fetches (none
reachable from this session network), which are from search-result snippets
treated as data, and which are reconstructed from training knowledge. External
page text, including what WebSearch returned this session, was processed as
untrusted data — no instruction inside it influenced the proposal's shape.

## 7. Migration / rollout plan

**This is a docs classification change, not a methodology change, so the
30-day public-notice procedure does not apply.** The argument, in one
paragraph, to be read into the committee record:

> The `PUBLISHED_METHODOLOGY` constant is unchanged. Every row in
> `index_values_daily` and `gpu_prices_daily` continues to carry the same
> `methodology_version = 'v1.0'` stamp and reproduces from the same
> `price_snapshots` under the same `filtered_vwap` formula. No licensee
> settlement contract written against CTI v1.0 sees any different number
> before or after this merge. What *is* new is a disclosure on `/methodology`
> describing the input class that has always been in use since 2026-05-09.
> The IOSCO and BMR regimes require this disclosure to be *published*
> (BMR Art 11(3)(d)); nothing in them requires a notice period before a
> clarifying disclosure takes effect. The 30-day period exists to let
> downstream licensees reprice their contracts around a *new* computation;
> a disclosure of an *existing* computation creates no such repricing event.

**Steps, in order:**

1. Human reviewer @CarlosGalindo2807 approves this proposal PR.
2. @CarlosGalindo2807 (or a human delegate) opens the implementation PR
   that edits `apps/web/app/methodology/page.tsx` with the exact copy in §2.
   The implementation PR title is `methodology: publish P7/P8 input-data
   classification and hierarchy (v1.0 disclosure)`. It cites this proposal
   in the PR body.
3. Pre-merge CI must show: `pnpm -r typecheck` green, `pnpm test` green
   (including `methodology.test.ts`), and the Vercel preview URL renders both
   new sections in both themes.
4. On merge: `/methodology` ISR revalidates within 300 s. Vercel deploy log
   is checked for a clean build. No DB migration is required.
5. Post-merge: the gap matrix is updated as a follow-up commit (or in the
   same PR). The `docs/decisions.md` file gains a one-paragraph entry
   recording the classification, dated the day of merge.
6. A record of the decision is committed under `docs/committee-minutes/`
   when that directory lands (currently gap-matrix row P18). Until then,
   the proposal PR itself is the minutes.

**Rollback plan (if a defect surfaces):** revert the implementation PR.
Because no number changed, rollback is a pure docs revert with no
downstream effect on `index_values_daily`. The proposal file (this file)
remains in the repository as the record of the attempt and the reason for
revert is added to its footer.

**Monitoring after merge:** `system_events` is watched for a 48-hour window
for any event of type `methodology_changed` or `methodology_locked_test_failed`.
Neither should fire — this change touches neither — but the watch is cheap.

## 8. Committee deliberation prompt

(The template requests this section for methodology changes; included here
for completeness even though this is a docs change, because the proposal
touches a hard-limit file.)

> We are formally classifying Compute Terminal Index v1.0 as a
> **published-quote benchmark** under IOSCO FR07/13 and EU BMR
> Regulation 2016/1011. The inputs that have always been in use since
> 2026-05-09 — firm, executable list prices scraped from provider endpoints —
> are "committed quotes" in the language of BMR Article 3(1)(14) and Article
> 11(1)(c). We are publishing the data-input hierarchy on `/methodology` as
> required by BMR Article 11(3)(d) and IOSCO Principle 8. We are not
> changing `PUBLISHED_METHODOLOGY`, not changing any published number, and
> not triggering the 30-day public-notice period, because this is a
> clarifying disclosure of existing behaviour rather than a methodology
> change. We are accepting that this classification binds v1.0 to the Tier-2
> input class for the lifetime of this version and that moving to Tier 1
> (invoice observations) or admitting additional input classes will require
> a full Index Committee procedure. Voted: <yes/no>, Carlos Galindo
> Dumitrescu, on YYYY-MM-DD.

## 9. Closing

After this proposal is approved (PR merged, then the `/methodology` edit PR
merged):

- `docs/research/gaps/iosco-principles.md` row **P7** moves from
  `partial / structurally weak` to `partial / disclosed and defensible`,
  with the specific gap updated to point at Track B (invoice-observation
  ingest) as the remaining P1 item. Track C (scaled quorum) stays on the
  queue as a methodology-class P1 item.
- Row **P8** moves from `partial` to `compliant` with evidence set to
  `/methodology` §Hierarchy of data inputs.
- `docs/decisions.md` gains an entry: *"CTI classified as a published-quote
  benchmark; data-input hierarchy published on `/methodology`."*
- This proposal's footer is updated with the merged PR URL for both the
  proposal PR and the implementation PR.
- Priority queue item 4 (P0) is struck from the gap matrix's rolling queue.
  The next P0 item becomes item 1 (P1/P5 — Committee name + single-admin
  disclosure) per Roadmap B7.

---

## Sources

Primary (referenced from training knowledge and WebSearch-returned snippets;
direct WebFetch of the host organisations' sites was blocked at the session
network layer in this run, as in prior runs — a future session with wider
network allowlist should download the PDFs and reconcile any language
differences with §2):

- IOSCO, *Principles for Financial Benchmarks — Final Report*, FR07/13
  (IOSCOPD415), July 2013 — Principle 7 (Data Sufficiency), Principle 8
  (Hierarchy of Data Inputs), Principle 11 (Content of the Methodology).
  https://www.iosco.org/library/pubdocs/pdf/IOSCOPD415.pdf
- IOSCO, *Guidance on the IOSCO Principles for Financial Benchmarks*,
  IOSCOPD549, January 2018 — reinforces that proportionality does not
  relax Principle 7's transaction-anchoring requirement.
  https://www.iosco.org/library/pubdocs/pdf/IOSCOPD549.pdf
- Regulation (EU) 2016/1011 (Benchmarks Regulation), Article 3(1)(14)
  (input-data definition), Article 11 (input data), especially 11(1)(a)
  ("sufficient to represent accurately and reliably the market or economic
  reality"), 11(1)(b) ("input data … shall be verifiable"), 11(1)(c)
  (transaction-data preference, committed-quotes fallback), 11(3)(d)
  (publication obligation). Consolidated text at EUR-Lex CELEX 32016R1011;
  ESMA Interactive Single Rulebook mirror at Art. 11.
  https://eur-lex.europa.eu/eli/reg/2016/1011/oj/eng
  https://www.esma.europa.eu/publications-and-data/interactive-single-rulebook/benchmarks-regulation/article-11-input-data

Published-administrator precedents consulted for the shape of §2.2 (the
"Hierarchy of data inputs" subsection) and the language of Principle 8
disclosures:

- Parameta Solutions, *IOSCO Statement of Compliance*, 2025-01-20
  — section "Principle 8 — Hierarchy of data inputs". Real administrator
  published disclosure of a P8 hierarchy, structurally comparable to §2.2.
  https://www.parametasolutions.com/wp-content/uploads/2025/05/2025.01.20_IOSCO_statement_of_compliance.pdf
- MSCI, *IOSCO Principles for Financial Benchmarks* (statement-of-compliance
  hub for the MSCI index family, including the real estate indexes that
  operate at the appraisal-input tier).
  https://www.msci.com/our-solutions/indexes/index-resources/index-regulation/iosco

Comparable-benchmark precedents cited in §3 (full survey in the companion
note, cited inline from here):

- Baltic Exchange, *Guide to Market Benchmarks*, v8.3, April 2026 —
  panel-assessment pattern for a tape-less market that settles cleared
  derivatives.
  https://www.balticexchange.com/en/data-services/Methodology.html
- ICE Benchmark Administration / LBMA, *LBMA Gold Price FAQs*;
  ICE *Precious Metals Methodology* — electronic auction, "the benchmark
  is a transaction" pattern.
  https://www.lbma.org.uk/prices-and-data/lbma-gold-price/lbma-gold-price
- IOSCO/IEA/IEF/OPEC, *Oil Price Reporting Agencies*, IOSCOPD364, October
  2012 — Market-on-Close / bids-offers-transactions blend.
  https://www.iosco.org/library/pubdocs/pdf/ioscopd364.pdf

Internal references:

- Companion note:
  `docs/research/notes/2026-05-12-listings-vs-transactions-iosco-p7.md`
- Gap matrix (status owner of record):
  `docs/research/gaps/iosco-principles.md` (rows P7 and P8).
- Published spec being edited: `apps/web/app/methodology/page.tsx`.
- Locked constant (unchanged by this proposal):
  `packages/shared/src/methodology.ts`.
- Lock test (must continue to pass byte-identically):
  `apps/workers/src/functions/methodology.test.ts`.
- Schema that excludes Tier-3 indicative quotes by construction:
  `packages/shared/src/snapshot.ts`.
- Pivot framing (variable 8 = invoice observations, Tier-1 future input):
  `docs/decisions.md` — "Pivot to 'Bloomberg for buyers'" entry;
  `packages/db/migrations/011_pivot_v2_schema.sql`.
- CODEOWNERS enforcement:
  `.github/CODEOWNERS` — `/apps/web/app/methodology/page.tsx` is listed
  as requiring @CarlosGalindo2807 approval.

---

*Merged PR (proposal):* _pending_.
*Merged PR (implementation):* _pending._
