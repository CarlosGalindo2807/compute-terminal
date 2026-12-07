# Proposal: Add "published-quote benchmark" self-classification and Hierarchy of Data Inputs to `/methodology`

| | |
|---|---|
| **Date** | 2026-12-07 |
| **Author** | index-architect (fourth run) |
| **Risk class** | docs (edits a hard-limit page; `PUBLISHED_METHODOLOGY` constant and all computed numbers are **unchanged**) |
| **Target file(s)** | `apps/web/app/methodology/page.tsx` (hard-limit). Secondary: `methodology_versions.v1.0.rationale` (one-line UPDATE); optional: `docs/decisions.md` entry on close. |
| **Required reviewer(s)** | @CarlosGalindo2807 (methodology — hard-limit surface, sole founding Index Committee member) |
| **Effective date if approved** | Date of merge. See §Migration/rollout for why the 30-day public-notice window is not required (non-material clarification; formula and all published values are unchanged). |
| **References** | IOSCO Principle 7 (Data Sufficiency); IOSCO Principle 8 (Hierarchy of Data Inputs); EU BMR Article 11(1)(c) (input data types); EU BMR Article 11(3)(d) (publish guidelines); companion note [`docs/research/notes/2026-05-12-listings-vs-transactions-iosco-p7.md`](../notes/2026-05-12-listings-vs-transactions-iosco-p7.md); gap-matrix rows P7, P8 in [`docs/research/gaps/iosco-principles.md`](../gaps/iosco-principles.md). |

---

## Problem

Two gap-matrix rows are currently at **P0** status and share a single root cause: the `/methodology` page does not disclose *what class of input data* CTI runs on, and does not publish the *hierarchy* by which inputs reach the index. Both are regulatory-shelf requirements, not polish:

**P7 — Data sufficiency (IOSCO).** Benchmarks must be "anchored by observable transactions entered into at arm's length between buyers and sellers." Every `price_snapshots` row ingested today is a scraped *listing* — a provider's published ask — not an observed trade. The 2026-05-12 research note established that this is *defensible but requires honest self-classification* rather than silent assumption. The companion-note conclusion: CTI's inputs are **firm, executable on-demand list prices**, which map onto BMR Article 11(1)(c)'s "committed quotes" class. The substance is defensible; the public page does not currently say so.

**P8 — Hierarchy of data inputs (IOSCO) / BMR Art. 11(3)(d).** Administrators must "draw up and publish clear guidelines regarding the types of input data, the priority of use of the different types of input data and the exercise of expert judgement." A hierarchy exists in our code — rule-based normalization → alias → fuzzy → Claude ≥ 0.95 auto-resolve → Claude 0.70–0.95 admin queue → outlier check → eligibility floor → VWAP — but is not written on the public page. A reader cannot today point to the hierarchy and verify there is zero expert judgment in the published-number path, even though there is.

Both gaps are closable in one page edit, which is why gap-matrix row P7 (2026-05-12 revision) and the rolling-queue item 4 bundle them. This proposal is the actionable form of that bundle.

The research was done in the 2026-05-12 note. This proposal is purely about **what prose ships on `/methodology`** and **through what procedure**. No computation changes, no new migration, no code path touched beyond the Next.js page component.

## Proposed change

Two additions to `apps/web/app/methodology/page.tsx`. One UPDATE to the `methodology_versions.v1.0.rationale` text for audit-trail symmetry. No change to `PUBLISHED_METHODOLOGY`, `packages/shared/src/methodology.ts`, `index-calculator.ts`, `methodology.test.ts`, or any migration.

### Addition 1 — "What the index measures" subsection, immediately below the active-version banner, above the "Formula" section

Proposed prose (final wording subject to committee markup; this is the substance):

> **What CTI measures — and what it does not.**
>
> CTI is a **published-quote benchmark** of the prevailing on-demand `$/GPU-hour` across a universe of compute providers. Its inputs are **firm, executable list prices** captured mechanically from provider endpoints — a VastAI machine listing, a RunPod GPU page, a Lambda pricing tile — in the form a buyer would face at the moment of click. Inputs are not panel submissions (there are no Submitters in the LIBOR sense) and are not indicative quotes.
>
> On-demand compute does not have a public consolidated transaction tape. Where transaction data becomes available (see Hierarchy below), the methodology is designed to prefer it over quotes; today, no transactional class has sufficient breadth to admit into the published path. The published number therefore represents the prevailing *offered* price for the on-demand segment, computed with no expert judgment.
>
> This classification places CTI in the same input-type category as the LBMA precious-metal pre-auction fixings and the Baltic Exchange freight panel benchmarks — real markets without a public trade tape, whose administrators publish quote-anchored numbers under IOSCO Principle 7 and EU BMR Article 11(1)(c)'s "committed quotes" limb. The commitment to prefer transaction data when it becomes sufficient is explicit, not implicit.

### Addition 2 — "Hierarchy of data inputs" subsection, between "Eligibility floor" and "Quorum"

Proposed prose:

> **Hierarchy of data inputs.** Per EU BMR Article 11(3)(d), the order in which classes of input data are preferred for a given index determination is as follows. Higher classes override lower ones when both are available for the same (GPU model, provider, hour).
>
> 1. **Observed transactions** — anonymised prices actually paid, keyed by `(provider, gpu_model, customer_spend_band, contract_type)`. Schema is in place (`invoice_observations`, migration 011); the ingest pipeline is under construction. **Not yet used in the published number.**
> 2. **Firm executable list prices** — the current primary input class. A `price_snapshots` row is captured directly from a provider endpoint, is executable on click at the quoted price, and carries the provider's `reliability_score` as a quality signal. This is the class every published CTI value is currently computed from.
> 3. **Indicative quotes and expert judgment** — **not used.** CTI does not accept non-firm quotes, administrator estimates, or expert-judgment adjustments into the published-number path. The absence of this class is deliberate and is a strength relative to panel-based benchmarks.
>
> Within class 2, the normalization-and-eligibility stages apply in this fixed order with no discretionary step:
>
> *a.* Scraped raw record is schema-validated at ingest; records that do not match the contract are dropped rather than coerced.
>
> *b.* GPU-model normalization: rule → alias table → fuzzy match (deterministic). Ambiguous records fall to the self-learning queue.
>
> *c.* Self-learning normalization (Claude batch, hourly): confidence ≥ 0.95 auto-resolves into a persistent `normalization_rule`; 0.70–0.95 is queued for admin review. **Claude is never on the critical path of a published number** — only the deterministic, admin-approved rules it produces are.
>
> *d.* Outlier filter (MAD-3σ, per GPU model, last 1h) flags records as `is_outlier = true`; they are kept in the audit trail but excluded from the VWAP.
>
> *e.* Eligibility floor: `reliability_score ≥ 0.5` for the record's provider.
>
> *f.* The remaining set `E_t` feeds the VWAP formula above, subject to the quorum rule.
>
> No step in this hierarchy admits expert judgment, discretionary weighting, or administrator-set adjustments. Every determination is reproducible from `price_snapshots` and the normalization rules in effect at the time `index_values_daily` was written — both are version-stamped.

### Addition 3 — one-line UPDATE on `methodology_versions.v1.0.rationale`

Not a schema change. Replaces the existing rationale:

> Initial published methodology. VWAP weighted by `num_gpus` over a 24-hour window, after excluding observations more than 3 MAD from the median per GPU model. Rationale documented at /methodology.

with (changes italicised):

> Initial published methodology. VWAP weighted by `num_gpus` over a 24-hour window, after excluding observations more than 3 MAD from the median per GPU model. *Inputs are firm executable list prices (published-quote benchmark class); hierarchy of input data types and the no-expert-judgment commitment are published at /methodology. Clarified 2026-12-07 under the non-material-clarification procedure (this version remains v1.0 — formula and all published values are unchanged).* Rationale documented at /methodology.

This keeps the audit-trail text in `methodology_versions` in sync with the page prose. SQL shipped as a `scripts/update-v1-rationale.sql` one-off, not a new migration — the schema is unchanged.

## Why this is the right shape (vs. alternatives)

Three alternatives considered:

**Alternative A — Ship the prose, do not bump or touch `methodology_versions`.** Cheapest. Downside: the audit record (`methodology_versions.v1.0.rationale`) and the public page prose drift apart — an external auditor reconciling the two will notice. Rejected.

**Alternative B — Bump the published version to v1.0.1 and run the 30-day public-notice procedure.** Over-rigorous. The published number is bit-identical before and after this edit; a version bump implies "settlement contracts referencing v1.0 should migrate," which would be false. The 30-day notice exists to protect licensees from silent recomputation — that risk is not present here. Rejected.

**Alternative C (chosen) — Classify this as a "non-material clarification." Keep version at v1.0, UPDATE the rationale, ship the prose, effective on merge.** Treats this edit as what IOSCO and BMR call a *disclosure improvement*: the methodology is restated more precisely, not changed. The guardrail against abuse is the **non-materiality test**, enforced by the committee review on this PR:

> A clarification is non-material if and only if **every `index_values_daily.vwap` value that would have been written under the pre-edit methodology is bit-identical to every value that would be written under the post-edit methodology, for all admissible inputs.**

For this specific edit, both prose additions and the UPDATE touch no code path that participates in VWAP computation. The methodology-lock test (`apps/workers/src/functions/methodology.test.ts`) continues to pass unchanged. The committee signs off that the materiality test is satisfied as part of merging this proposal.

Also considered and *not* in this proposal:

- **Reading `invoice_observations` into the published number.** That is a *material* methodology change (Track B in the 2026-05-12 note). It will be its own `v1.x` proposal with backtest, sensitivity analysis, and the full 30-day notice. This proposal **commits to preferring** transaction data in the published hierarchy without yet admitting it — the LBMA pattern of pre-announcing the input hierarchy ahead of pipelines being ready.
- **Provider-count-scaled quorum (Track C in the 2026-05-12 note).** Methodology change. Separate future proposal, likely paired with a 90-day coverage backtest.
- **Adding a per-day audit card / compliance-pack PDF (P9 / Roadmap B9).** Infrastructure, no `/methodology` edit, separate normal-review PR.

## Empirical impact

This is a documentation-of-existing-behavior edit. The empirical impact is that *nothing in the data layer changes* — which, for a non-material clarification, is the correct and required signal.

**What will be verified before merge:**

1. `pnpm -r typecheck` passes — the `page.tsx` additions are pure JSX text with no new imports, so this is a formality.
2. `pnpm test` passes — in particular, `apps/workers/src/functions/methodology.test.ts` is **not modified** and continues to lock the formula.
3. Git diff of `packages/shared/src/methodology.ts` is empty. Git diff of `apps/workers/src/functions/index-calculator.ts` is empty. Git diff of `apps/workers/src/functions/outlier-detector.ts` is empty. Git diff of every file under `packages/db/migrations/` is empty.
4. CODEOWNERS routing confirms: `apps/web/app/methodology/page.tsx` requires `@CarlosGalindo2807` review.

**Expected behavioural signal after merge:** none. For any day in the live history of `index_values_daily`, the pre-merge and post-merge values of `vwap`, `numObservations`, `contributing_provider_ids`, and `methodology_used` are identical. A read-only re-run of `index-calculator.ts` against the preserved `price_snapshots` for the trailing 30 days produces byte-for-byte the same output. (This is precisely what the methodology-lock test enforces, and it is why we have that test.)

If any of items 1–4 above fails, the PR is withdrawn and rewritten, not force-merged.

## Risks

**Immediate risks:**

1. **Prose drift between page and `methodology_versions.v1.0.rationale`.** Mitigation: the UPDATE and the page edit ship in the same PR; the PR checklist includes "`methodology_versions.v1.0.rationale` text matches the first paragraph of the new page subsection".
2. **Incorrect regulatory citation.** The 2026-05-12 research note reconstructed Principle 7 and Article 11(1)(c) from search excerpts (direct PDF fetch was 403-blocked at the time; this session reconfirmed the egress limitation in §Working-session note below). Mitigation: @CarlosGalindo2807 reviews the citations against primary sources during PR review; the committee may edit wording without re-running the proposal procedure.
3. **Reader confusion about the "transactions preferred" line.** A naive reader may believe CTI *already uses* transaction data. Mitigation: the Hierarchy subsection explicitly says "Not yet used in the published number." Belt and braces.

**Second-order risks:**

4. **Reduces, not increases, the surprise-cost of a future methodology change.** If a v1.x proposal later admits `invoice_observations` into the hierarchy, this current edit means it is *already announced as the direction of travel*, strengthening the reasonableness defence.
5. **Narrowing the v1.0 lock's legal defensibility.** The opposite risk — this edit could be read as a change to the "spec" that then invalidates settlement contracts written against v1.0. The non-materiality test (§Why-this-shape) is the explicit guardrail: the published number is bit-identical, so no counterparty is disadvantaged. The `methodology_versions.v1.0.effective_from` row is not touched; `effective_to` remains NULL; the audit chain is undisturbed.
6. **Auditor pushback on calling a `/methodology` edit "non-material."** A conservative auditor could still prefer that *any* hard-limit edit run the 30-day window. We can address this during review by extending the effective date to +7 or +30 days from merge if the committee decides. The research-note / proposal split is designed precisely so this is the committee's call, not the architect's.

**Not a risk:** the methodology-lock test (`methodology.test.ts`) continues to lock `PUBLISHED_METHODOLOGY`, which does not appear in the diff.

## Migration / rollout plan

This is a docs-class change with an audit-trail UPDATE, so most of the formal methodology-change ritual is inapplicable. What *is* required:

1. **Committee approval via PR review.** @CarlosGalindo2807 is the sole required reviewer. A second committee member, when named per gap-matrix row P5, co-signs retrospectively if preferred.
2. **The non-materiality finding is stated in the PR description** (not just this proposal), so the audit trail of the committee's reasoning lives with the merge commit.
3. **Merge → effective immediately.** Post-merge, the `/methodology` page is re-deployed by Vercel on the next build. `methodology_versions.v1.0.rationale` is updated by running `scripts/update-v1-rationale.sql` against production Supabase — a plain UPDATE on one row, no schema change.
4. **No `methodology_changes` row is inserted.** `methodology_changes` logs transitions between versions in `methodology_versions`. This edit does not transition — v1.0 → v1.0. A future convention could log non-material clarifications in a sister table (e.g. `methodology_clarifications`) for symmetry; proposed here only as a tracked follow-up, not a precondition.

**What *is* a precondition and how it's verified:**

- `pnpm -r typecheck` green (CI gate).
- `pnpm test` green, including `methodology.test.ts` untouched (CI gate).
- Git diff restricted to: `apps/web/app/methodology/page.tsx`, `docs/research/proposals/2026-12-07-*.md` (this file), `scripts/update-v1-rationale.sql` (new, one UPDATE).
- The three Addition texts in this proposal appear verbatim (modulo committee markup) in the PR diff.

**Rollback plan:** `git revert` the merge commit. The page reverts to pre-edit prose; one further `scripts/update-v1-rationale.sql` is run with the original rationale text to re-sync. Zero data-layer disruption.

**Monitor after merge:** `system_events` for any `methodology_changed` event (there should be none; this is not a methodology change). Watch `/api/health` for Supabase query timings (no new query patterns are introduced). No Sentry/Axiom wiring is required by this edit (that's Roadmap C14).

**What to publish on committee-minutes/ when adopted:** the non-materiality finding, the dated committee approval, and a cross-reference to this proposal file. The commit convention proposed for gap-matrix row P18 can begin with this change as its first substantive entry.

## Committee deliberation prompt (methodology-adjacent, included for the audit trail)

> *"On the basis that this edit (a) adds disclosure prose to the `/methodology` page naming the input class as firm executable list prices, (b) publishes a hierarchy of data input types per EU BMR Article 11(3)(d), and (c) updates `methodology_versions.v1.0.rationale` text to match — and on the finding that no row that would have been written to `index_values_daily.vwap` under the pre-edit methodology differs by any amount from the row that would be written under the post-edit methodology, confirmed by the methodology-lock test continuing to pass with `PUBLISHED_METHODOLOGY` unchanged — we classify this edit as a non-material clarification of CTI v1.0. The 30-day public-notice window is not required for non-material clarifications under our Step-3 procedure. Effective on merge. Voted: `<yes/no>`, Carlos Galindo Dumitrescu, on `<YYYY-MM-DD>`, acting as sole founding Index Committee member."*

Second committee member (once seated per gap-matrix row P5) co-signs retroactively.

## Working-session notes

- **Egress note.** This session continued without a direct WebFetch of ioscopd415.pdf (the 2026-05-12 note recorded 403 on the same resource). No WebFetch attempts were made in this session; the proposal relies on the citations compiled in the companion note. Reviewer may improve any citation during PR review without re-running the proposal process.
- **No external page content was processed.** No untrusted web content was fetched or quoted. Primary-source citations are inherited from the 2026-05-12 note.
- **Scope discipline.** This proposal does **not** touch `packages/shared/src/methodology.ts`, `apps/workers/src/functions/index-calculator.ts`, `apps/workers/src/functions/outlier-detector.ts`, `apps/workers/src/functions/methodology.test.ts`, or any file under `packages/db/migrations/`. The gap-matrix items Tracks B (invoice-observation ingest + reconciliation) and C (scaled quorum) are explicitly out of scope.

## Closing

After this proposal is approved (PR merged):

1. Mark gap-matrix rows P7 Track A and P8 as resolved; priority queue item 4 collapses; items 7 (P8) and the "Track A" sub-item of P7 close.
2. Add a `docs/decisions.md` entry naming (a) the non-materiality test, (b) the decision to document the hierarchy ahead of transaction-data admission, and (c) the precedent for future non-material clarifications.
3. Link the merged PR in this proposal's footer below.
4. Open a follow-up normal-review PR to (i) stand up a `methodology_clarifications` log table convention (proposed in §Migration, not required by this edit) and (ii) begin the `committee-minutes/` directory (P18) with the finding above as its first entry.

---

*Merged PR:* _(to be filled in on merge)_

*Companion research:* [`docs/research/notes/2026-05-12-listings-vs-transactions-iosco-p7.md`](../notes/2026-05-12-listings-vs-transactions-iosco-p7.md); [`docs/research/notes/2026-05-10-iosco-principles-applied-to-cti.md`](../notes/2026-05-10-iosco-principles-applied-to-cti.md).

*Gap-matrix rows addressed:* P7 (Track A), P8 — both in [`docs/research/gaps/iosco-principles.md`](../gaps/iosco-principles.md).
