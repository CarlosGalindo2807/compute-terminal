# Proposal: Published-quote self-classification + data-input hierarchy on `/methodology`

| | |
|---|---|
| **Date** | 2026-12-24 |
| **Author** | index-architect (fourth run) |
| **Risk class** | docs — but on a **hard-limit surface** (`apps/web/app/methodology/page.tsx`), so proposal + Committee review required per charter. No change to `PUBLISHED_METHODOLOGY` constant, no change to the published daily number, no change to the lock test. |
| **Target file(s)** | `apps/web/app/methodology/page.tsx` (add two sibling sections after "Quorum"); no change to `packages/shared/src/methodology.ts`; no change to `apps/workers/src/functions/*`; no new migration. |
| **Required reviewer(s)** | @CarlosGalindo2807 (hard-limit CODEOWNER, sole founding Committee member) |
| **Effective date if approved** | PR merge date. **No 30-day public-notice period is required** — this proposal adds disclosure *about* the existing published methodology; it does not change the formula, parameters, universe, outlier filter, quorum, reliability floor, or anything that moves `index_values_daily.vwap`. The 30-day notice procedure on `/methodology` Step 3 attaches to "a formula change" (methodology version bump); this is a v1.0 disclosure-only edit, so no version row changes. See §Migration / rollout plan for the explicit Committee question on this point. |
| **References** | IOSCO FR07/13 **Principle 7** (Data Sufficiency) and **Principle 8** (Hierarchy of Data Inputs); EU BMR **Regulation (EU) 2016/1011 Article 11(1)(c)** (committed quotes) and **Article 11(3)(d)** (published hierarchy and expert-judgment guidelines). Research substrate: `docs/research/notes/2026-05-12-listings-vs-transactions-iosco-p7.md`. Gap rows closed: `docs/research/gaps/iosco-principles.md` **P7** (Track A) + **P8**. |

---

## Problem

Gap-matrix rows **P7** and **P8** are both open and both P0 in the priority queue (queue items 4 and 7 before this proposal; after merge, P7 Track A and all of P8 close in one edit).

The 2026-05-12 research note — "Listings vs. transactions — can CTI honestly claim IOSCO Principle 7?" — mapped the exposure in detail. The headline diagnosis:

- Every CTI input is a scraped executable **listing**, not an observed trade.
- There is no public consolidated transaction tape for on-demand GPU compute.
- IOSCO P7 and BMR Art 11(1) require that inputs be "transaction data, if available and appropriate," and non-transaction data (including "committed quotes") is permitted only "if transaction data is not sufficient or is not appropriate" and only when the administrator has published clear guidelines on the hierarchy of input types and expert judgment (BMR Art 11(3)(d)).
- CTI's `/methodology` page today publishes the formula, the outlier filter, the eligibility floor, and the quorum — but does **not** publish (a) what class of input data CTI uses, (b) why that class is used rather than transactions, (c) the ordered hierarchy of input types CTI recognises.

Until that disclosure exists on the page, an external reviewer (auditor, licensee counsel, regulator-registration examiner) can legitimately read `/methodology` and conclude either (i) CTI is overclaiming compliance with P7/Art 11, or (ii) CTI has not thought through its data-input discipline. Both readings are worse than the truth, which is the LBMA/Baltic/PRA pattern of *owning the limitation* — a benchmark of a real tape-less market, built on firm executable quotes, with a stated hierarchy and a stated path to transactional anchoring (the latent `invoice_observations` layer).

The note designated the `/methodology` self-classification + hierarchy edit as "next session's most valuable single deliverable" and the gap matrix's rolling priority queue elevated it to P0 item 4 (closing two P-rows at once). This proposal is that edit.

## Proposed change

Add two new sibling subsections on `apps/web/app/methodology/page.tsx`, placed immediately after the existing **"Quorum"** `<h3>` (currently ends around line 134 of the file) and before the existing **"Index Committee"** `<h2>` section. No existing copy is edited. No code path changes.

### New subsection 1: "Data input classification" (addresses IOSCO P7 / BMR Art 11(1))

Proposed heading and body copy (ready for paste; the exact HTML/TSX is a mechanical translation once this proposal is approved):

> ### Data input classification
>
> CTI is a **published-quote benchmark**. Every input `p_i` is a firm,
> executable on-demand list price captured directly from a provider's own
> price endpoint — a configuration a buyer can transact on, at the quoted
> price, in the moment of capture.
>
> On-demand GPU compute has no public consolidated transaction tape.
> Providers do not publish executed-trade prints; there is no
> exchange, no clearing house, and no IOSCO-compliant trade-reporting
> venue for GPU-hours today. Per the data hierarchy below,
> **transaction data is preferred where available** — the `invoice_observations`
> schema (migration 011) is CTI's designed home for anonymised,
> buyer-contributed effective-price data, and a reconciliation report
> between the published listing-based index and observed effective prices
> is on the research roadmap. Pending that ingestion, the published
> number is computed from firm executable quotes.
>
> This classification places CTI's inputs in the "committed quotes"
> category of EU BMR Article 11(1)(c), and in IOSCO FR07/13's
> non-transactional-data category permitted as an adjunct or supplement
> to a benchmark anchored in a real arms-length cash market. The
> arms-length cash market exists and is large: on-demand GPU rental is a
> competitive market with multiple providers, continuous liquidity, and
> prices formed by supply and demand. The published CTI number is
> computed from that market's own offer book, mechanically, with **no
> expert judgment** and no survey step.

### New subsection 2: "Hierarchy of data inputs" (addresses IOSCO P8 / BMR Art 11(3)(d))

Proposed heading and body copy:

> ### Hierarchy of data inputs
>
> Each input snapshot is admitted to the published calculation only after
> passing an ordered sequence of deterministic checks. Each stage is
> code, not judgment; the file path for each is published below the
> table so the hierarchy is reproducible from this page alone.
>
> | Rank | Stage | Decision rule | Published file |
> |---|---|---|---|
> | 1 | Schema validation | Snapshot must match the Zod contract (`provider_slug`, `gpu_model_raw`, `price_per_hour`, `num_gpus`, `captured_at`, `currency`). Any schema failure drops the row to a dead-letter event. | `packages/shared/src/schemas/*` |
> | 2 | GPU-model normalization — rule match | Deterministic lookup against `normalization_rules`. Highest-priority path. | `core/normalizer.py` (fast-path) |
> | 3 | GPU-model normalization — alias | Alias table lookup. | `core/normalizer.py` |
> | 4 | GPU-model normalization — fuzzy | Deterministic string-distance match against the canonical catalog. | `core/normalizer.py` |
> | 5 | GPU-model normalization — model-assisted, auto-admit | Claude-assisted resolution with confidence `≥ 0.95` writes a new `normalization_rule` and admits future matches via stage 2. | `apps/workers/src/functions/normalize-unmatched.ts` |
> | 6 | GPU-model normalization — model-assisted, admin queue | Claude-assisted resolution with confidence `0.70–0.95` is held in `/admin/unmatched` and does **not** enter the published calculation until a human promotes it. | `apps/workers/src/functions/normalize-unmatched.ts` |
> | 7 | Outlier filter | MAD-3σ per-GPU-model filter; outliers are retained in `price_snapshots` with `is_outlier = true` for audit but excluded from `E_t`. | `apps/workers/src/functions/outlier-detector.ts` |
> | 8 | Provider eligibility | `reliability_score ≥ 0.5` — else the snapshot is excluded from `E_t`. | `packages/shared/src/methodology.ts` |
> | 9 | Window & universe | Must fall inside `[t − 24h, t)` and `gpu_model ∈ I.universe`. | `apps/workers/src/functions/index-calculator.ts` |
> | 10 | Quorum | `|E_t| ≥ 5` — else no value is published and an `index_value_skipped` event is recorded. | `packages/shared/src/methodology.ts` |
>
> **Expert judgment.** No stage of the published-number pathway uses
> human judgment at computation time. Admin-queue entries (stage 6) are
> promoted or rejected before they can affect any future calculation;
> their decisions are logged in `normalization_rules` with the approving
> admin's identity and the timestamp. Catalog expansion (new GPU
> generations) follows the same pattern: a model flag proposes, a human
> approves, approvals are logged.
>
> **Transaction data hierarchy — forward position.** When
> `invoice_observations` ingest is live (schema already present via
> migration 011), observed effective prices will be published first as a
> read-only reconciliation report alongside the listing-based index, not
> as an input. Admission of invoice observations as a weighted input
> class above listings would be a new methodology version (`v1.x`),
> subject to the Index Committee's 30-day public-notice procedure. This
> proposal does not propose that admission; it only discloses the path.

### What the diff looks like

Approximate bounded diff — two new `<section>` blocks, following the existing "Quorum" `<h3>` pattern for consistency:

- Zero changes to `PUBLISHED_METHODOLOGY` or `PUBLISHED_METHODOLOGY_VERSION`.
- Zero changes to any `apps/workers/` file.
- Zero changes to the lock test `apps/workers/src/functions/methodology.test.ts`.
- Zero new migrations.
- Zero changes to the formula, parameters, universe, outlier filter, quorum, or reliability floor.
- One file touched: `apps/web/app/methodology/page.tsx`.
- Expected addition: roughly 90–120 lines of JSX (headings + two paragraphs + a `<table>`).

The proposal intentionally does not include the literal JSX. The copy above is ready; translating it into the page's existing component conventions (`display`, `mono`, `text-ink-secondary`, etc.) is an uncontroversial mechanical step that the implementation PR will do. Keeping the proposal copy-language rather than TSX-language keeps the Committee's attention on the policy question, not the formatting.

## Why this is the right shape (vs. alternatives)

Three alternatives were weighed against this one. The 2026-05-12 note did most of the comparative work; this section pulls out the decision.

### Alternative A: Say nothing — keep `/methodology` as it is today

**Why considered.** Fewest words shipped is fewest words to defend. CTI has never claimed P7 compliance, so it cannot be accused of overclaim.

**Why rejected.** Three reasons. (1) Silence is not a defense. A sophisticated reviewer reading the page today concludes the administrator has not thought through its input-data discipline — which is the worse of the two possible readings relative to the truth. (2) The first question in every licensee / auditor / regulator conversation CTI will ever have is "where do your prices come from?" The sooner that question has a one-link answer, the shorter every subsequent conversation is. (3) P7 is the pillar most frequently pressed on for any benchmark of a tape-less market — the LBMA, Baltic, and oil-PRA precedents all have *public, standing* disclosures of their input-data model. CTI should match.

### Alternative B: Claim unqualified P7 / Art 11 compliance

**Why considered.** The strongest marketing position would be a bold "IOSCO-compliant" badge on `/methodology`.

**Why rejected.** CTI cannot defend "transaction data is used when available" today, because the `invoice_observations` ingest is unbuilt. Claiming compliance now risks (a) a withdrawal / correction later, which is a far worse signal than never claiming it, and (b) misrepresentation under BMR if CTI ever operates in EU scope. The IOSCO Assessment Methodology (IOSCOPD562) rates administrators on *evidenced* adherence; a `/methodology` page that overstates the input class would fail a Level-3 assessment at the first question.

### Alternative C: Build `invoice_observations` ingest first, then publish

**Why considered.** The strongest-possible truth to put on `/methodology` is "here is our list-price index and here is our transaction-anchored reconciliation." That version of the page is strictly better than the version this proposal lands.

**Why rejected (as the single next step, not as a direction).** Shipping `invoice_observations` ingest is a multi-week workstream — redaction pipeline, customer-side submission flow, identity/consent, aggregation thresholds for privacy, UI. It is also gated on at least one willing invoice contributor, which is a sales conversation that is itself blocked on *this* disclosure existing (the licensee-conversation chicken-and-egg problem). Shipping the disclosure first costs ≤ one day of PR work and unblocks the conversations; the `invoice_observations` workstream then builds against a *stated* forward position, which is safer than building it first and then retrofitting the hierarchy copy around whatever got built. Track B from the 2026-05-12 note stays queued as the next workstream after this one.

### Chosen shape: Track A — self-classify + publish hierarchy (this proposal)

Smallest reversible change. No touch to any formula file. Turns a hidden weakness into a stated design position. Closes two P0 gap-matrix rows in one PR. Commits CTI publicly to the Track B workstream in language the Committee can hold the administrator to.

## Empirical impact

This proposal does not change the published number. The empirical signal that it is correct is therefore structural, not numerical:

- **Methodology lock test** (`apps/workers/src/functions/methodology.test.ts`) continues to pass unchanged — the test asserts on `PUBLISHED_METHODOLOGY`, which is untouched.
- **`index_values_daily.vwap`** is written by the same code path with the same parameters — zero drift.
- **`index_values_daily.methodology_version`** remains `v1.0` — no version row is added, no row changes.
- **`methodology_changes`** gets no new row — this is a disclosure edit on the hard-limit surface, not a formula change. See the Committee deliberation prompt below for the explicit question on this point.
- **The two page subsections** can be rendered and read; the implementation PR will include a screenshot of the rendered `/methodology` page with both new subsections visible.

The reviewer-facing signal that it is *useful*: an external reader of `/methodology` can, after this edit, answer the five questions an auditor's first pass tends to ask about P7:

1. *What class of input data does the benchmark use?* → Firm executable list prices (published-quote benchmark).
2. *Are those the preferred class per BMR Art 11(1)?* → No; transaction data is preferred where available, and a path to transaction data (invoice observations) is disclosed.
3. *Is a hierarchy of input types published per BMR Art 11(3)(d)?* → Yes — the 10-stage table.
4. *What role does expert judgment play?* → None at computation time; human approval exists only for catalog expansion and admin-queue normalization, both logged.
5. *Is the benchmark anchored in a real arms-length market?* → Yes — on-demand GPU rental, multi-provider, continuous.

Today, zero of those five questions are answerable from `/methodology` alone.

## Risks

### Immediate (merge-day) risks

- **Typo / inconsistency with code.** Low. The hierarchy table names files that exist and rules that are enforced today (see `docs/research/notes/2026-05-12-listings-vs-transactions-iosco-p7.md` §2 and the stage breakdown confirmed against `core/normalizer.py` and `apps/workers/src/functions/*`). The implementation PR reviewer (Carlos) is the CODEOWNER on the same files, so a drift would be caught in the same PR.
- **Build break.** Negligible. The edit is JSX in a page that already renders many `<section>` blocks.

### Second-order risks

- **Over-committing to a forward position.** The "transaction data hierarchy — forward position" paragraph commits the administrator in public to building invoice-observations reconciliation. If that workstream slips indefinitely, the gap between promised and shipped grows. *Mitigation:* the paragraph does not commit to a date and does not promise admission of invoice observations as an *input* — only as a reconciliation report. That is a soft, honest promise CTI can hold. Hardening it to a dated commitment is a future proposal, not this one.
- **Licensee misreading.** A reader might take "published-quote benchmark" as "advisory / indicative" (the LIBOR sense) rather than "firm executable" (the exchange sense). *Mitigation:* the first paragraph is explicit — "firm, executable … a configuration a buyer can transact on, at the quoted price, in the moment of capture." The comparison to BMR Art 11(1)(c)'s "committed quotes" class rather than to "estimated prices" is deliberate and primary.
- **Regulator-registration drift.** Once this disclosure is public, a regulator-registration examiner will hold CTI to it at exam time. *Mitigation:* that is a feature. The disclosure describes what the code already does; drift would mean the code changed without the page changing, which the CODEOWNERS gate on `/methodology` and on methodology files already prevents.
- **Narrows the v1.0 lock's defensibility.** The opposite risk: adding disclosure might narrow the ways a future Committee can argue "v1.0 was fine" if a defect surfaces. *Mitigation:* this proposal does not add new *obligations* — it describes existing behavior. An auditor-side argument that CTI complies with v1.0's stated input discipline is strengthened, not narrowed, by the discipline being written down.

### Risk this proposal is intentionally *not* taking

Admitting invoice observations as an *input class* in the hierarchy (above listings) would be a `v1.x` methodology change — full 30-day public notice, backtest, committee deliberation, migration row. This proposal does not take that step. The hierarchy table reserves no rank between stage 10 and stage 1 for a future invoice input; when that proposal is written, it will insert a new rank at an explicit position and justify it. Intentionally not pre-committing the slot keeps that decision open for the Committee that takes it.

## Migration / rollout plan

Infrastructure / docs edit — the methodology-change rollout plan does not apply. Specific steps:

1. **Proposal review.** This document opens as a PR. Carlos reviews as (a) CODEOWNER of `/methodology` and (b) sole founding Committee member. Discussion happens in PR comments. Re-opens if the Committee's answer to the deliberation prompt below is "no, this needs the 30-day procedure."
2. **Implementation PR.** Separate branch, separate PR, written against this proposal as the spec. Contents: the TSX edit on `apps/web/app/methodology/page.tsx`, no other files.
3. **Pre-merge checks on the implementation PR:**
   - `pnpm -r typecheck` passes.
   - `pnpm test` passes — `methodology.test.ts` must still lock `PUBLISHED_METHODOLOGY` at v1.0 unchanged.
   - Screenshot of the rendered `/methodology` page attached, both new subsections visible, no regression to surrounding sections.
4. **Merge.** Implementation PR merges into main. No database migration. No methodology-version row change. No webhook fires (`methodology_changed` is not raised).
5. **Post-merge monitoring.** `system_health_metrics.snapshots_per_hour` continues as before. No signal in `system_events` should change. If any `methodology_changed` event appears after this merge, it is a bug and C15 (roadmap) should page.
6. **Documentation flow-through.** After merge:
   - Update `docs/research/gaps/iosco-principles.md`: P7 row Track A status moves from "needs proposal" → "closed by PR #<n>"; P8 row status moves from "partial" → "compliant"; both revision log entries added.
   - Update `docs/decisions.md` with a new entry: "Published-quote self-classification (2026-12-24)" — what / why / what we'd reconsider.
   - Close the proposal with a link to the merged implementation PR in the footer.
7. **Rollback.** If the Committee decides post-merge that the disclosure is phrased wrongly, a corrective edit is a normal follow-up PR on the same hard-limit file. No data impact.

## Committee deliberation prompt (methodology only — see note below)

This proposal does not change the formula, so the methodology-only header is read loosely here. The Committee's decision record should resolve two explicit questions before merge:

> **Q1 — Public-notice treatment.** We are classifying this proposal as a
> **disclosure-only edit** to a hard-limit file, not a methodology change.
> Our reasoning: the 30-day public-notice procedure on `/methodology`
> Step 3 attaches to "a formula change" / version bump, and this edit
> adds no new behavior to any file that writes `index_values_daily.vwap`.
> The Committee affirms that disclosure edits to the hard-limit
> `/methodology` surface that (a) do not add new obligations beyond what
> the code already enforces and (b) do not change
> `PUBLISHED_METHODOLOGY` or `PUBLISHED_METHODOLOGY_VERSION` do NOT
> trigger the 30-day notice procedure. If the Committee disagrees, the
> implementation PR will instead be held under the notice procedure for
> an effective date of 2027-01-23 (30 days after a 2026-12-24 merge).
>
> *Voted: \<yes = no notice period / no = hold 30 days\>, Carlos Galindo Dumitrescu, on 2026-12-24.*

> **Q2 — Forward position on transaction data.** We are committing in
> public that `invoice_observations` reconciliation is on the research
> roadmap, without a date. The Committee affirms that this is the
> correct forward position, and that admission of invoice observations
> as a weighted *input* (rather than as a reconciliation report) is
> reserved for a future `v1.x` methodology change subject to the full
> 30-day public-notice procedure, backtest, and sensitivity analysis.
>
> *Voted: \<yes/no\>, Carlos Galindo Dumitrescu, on 2026-12-24.*

## Closing

After this proposal is approved (PR merged, implementation PR merged):

1. Mark `docs/research/gaps/iosco-principles.md` row **P7** Track A status as "closed by PR #\<n\>" with a date and revision-log entry.
2. Mark `docs/research/gaps/iosco-principles.md` row **P8** status as `compliant` with evidence pointer to the two new `/methodology` subsections.
3. Remove items 4 and 7 from the rolling priority queue; promote the next items (P3/P5 COI disclosure, P1 name the founding Committee member, P16 complaints email) up the queue.
4. Add a `docs/decisions.md` entry: "Published-quote self-classification (2026-12-24)" — see §Migration / rollout plan step 6.
5. Link the merged implementation PR in this proposal's footer.

Next-session work this proposal unlocks:

- **Backtest** of per-universe quorum thresholds (Track C from the 2026-05-12 note) — read-only against `index_values_daily` and `price_snapshots`; feeds a future methodology-class proposal for scaled quorum. Good next-session task.
- **Invoice-observations ingest design doc** — scoping the Track B workstream against the forward position this proposal now publishes.
- **Combined P3 / P5 / P16 disclosure proposal** — bundles COI, single-administrator declaration, and complaints SLA into one `/methodology` edit, same pattern as this one.

---

*Implementation PR link (fill on merge): — *
*Supersedes: — (first self-classification proposal)*
