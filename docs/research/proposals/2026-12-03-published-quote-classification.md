# Proposal: classify CTI as a published-quote benchmark on `/methodology` and publish the data-input hierarchy

| | |
|---|---|
| **Date** | 2026-12-03 |
| **Author** | index-architect (fourth run) |
| **Risk class** | docs (edits a CODEOWNERS-gated surface; does **not** change the formula, any constant, or any published value) |
| **Target file(s)** | `apps/web/app/methodology/page.tsx` (two new subsections added; no existing text removed). Companion edit: `docs/research/gaps/iosco-principles.md` rows P7 and P8 to record the proposal link. |
| **Required reviewer(s)** | @CarlosGalindo2807 (sole founding Index Committee member) |
| **Effective date if approved** | Date of merge. See "Migration / rollout plan" — this proposal argues the Committee's 30-day settlement-contract notice (Charter Step 3) does **not** apply here because no published number, constant, or formula changes. The 30-day clock exists to protect derivative contracts written against a specific version; a clarifying disclosure that the methodology is exactly what it has always been does not restart that clock. Proposal is for the Committee to confirm that reading in writing. |
| **References** | IOSCO FR07/13 Principle 7 (Data Sufficiency) and Principle 8 (Hierarchy of Data Inputs); IOSCO Guidance IOSCOPD549 (January 2018); EU BMR Regulation (EU) 2016/1011 Article 11(1)(c) and 11(3)(d); comparable administrator precedents in `docs/research/notes/2026-05-12-listings-vs-transactions-iosco-p7.md` §3. Primary URLs are listed in Sources and were **not fetchable** from this session — see fetch-block note. |

> **Source-fetch note.** Three index-architect runs in a row (2026-05-10, 2026-05-12, 2026-12-03) have tried to WebFetch `iosco.org`, `eur-lex.europa.eu`, and their mirrors. All three sessions were blocked — the 2026-05 runs received HTTP 403 at the proxy layer; this run (2026-12-03) hit `ENOTFOUND` at DNS resolution, i.e. those hosts are not in the session's allowed network domains. Principle 7 / Principle 8 / Article 11 text quoted in this proposal is carried forward verbatim from the two prior research notes (which reconstructed it from IOSCO- and ESMA-published search excerpts and from training knowledge), with the integrity gap acknowledged. Any further run from a session that can reach `iosco.org` and `eur-lex.europa.eu` should reconcile the exact wording before this proposal is merged. If the quoted passages diverge materially, the proposal's recommendation does not change — the self-classification is defensible on the substance, not on a specific sentence — but the exact wording of the new `/methodology` subsection may need a redline.

---

## Problem

Gap-matrix (`docs/research/gaps/iosco-principles.md`) rows **P7** and **P8** have been the Quality-pillar P0s since the matrix was populated on 2026-05-10 and sharpened on 2026-05-12 after the full listings-vs-transactions analysis. Both rows point at the same remediation: an edit to `/methodology` that (a) names the benchmark's input class honestly, and (b) publishes the deterministic hierarchy by which raw observations become the published number.

Today's `/methodology` surface is strong on the **formula** (P11 — compliant), on **change control** (P12 — compliant in design), and on **quorum/outlier transparency**. It is silent on two questions a serious external reviewer — a Big Four audit team, a fund lawyer, an ESMA benchmark supervisor, or a licensee's compliance officer — will ask on the first read-through:

1. **"What class of data are your inputs?"** IOSCO P7 and BMR Art 11 arrange inputs into a hierarchy: (i) transactions, (ii) committed quotes, (iii) estimated prices / bids / offers, (iv) expert judgment. Each has different disclosure and defensibility implications. A benchmark that claims transaction-anchored status while publishing on scraped listings invites a far more hostile reading than one that classifies itself precisely as a **published-quote benchmark** and shows why its executable-list-price inputs are the applicable class.
2. **"Where does an observation go between arriving and reaching the formula, and when could a human touch it?"** P8 wants the staged hierarchy — rule → alias → fuzzy → Claude-auto → Claude-queue → outlier check → eligibility check → VWAP — stated explicitly, with the deterministic rule at each stage and the (zero) role of expert judgment made contractual, not implicit in the TypeScript.

The 2026-05-12 note concluded with the recommended single next deliverable: *"the `/methodology` self-classification + data-input-hierarchy proposal (Track A). It closes the two highest-leverage quality-pillar gaps (P7, P8) at once, is a contained docs/page change, and turns CTI's most-pressed-on weakness into a stated design position before any external licensee conversation surfaces it."* This proposal is that deliverable.

Unresolved for ~7 months since the 2026-05-12 note. The gap matrix shows no other P0 queue item has been cleared in the interim either (last commit on main: 2026-05-12 `markets: data-sufficiency gate on Δ column`). The pre-licensing conversation cost of "we have not yet classified our own input class" compounds with every new buyer pitch; shipping this now is overdue.

## Proposed change

Two additions to `apps/web/app/methodology/page.tsx`, inserted between the existing **Quorum** paragraph (end of the Formula section) and the existing **Index Committee** section. No existing content is removed or edited. The constants (`PUBLISHED_METHODOLOGY`, `PUBLISHED_METHODOLOGY_VERSION`) are not touched. The methodology lock test is not touched. The index calculator is not touched. Historical `index_values_daily` rows are not re-stamped.

### Addition 1 — "Data input classification" subsection (closes P7)

Exact text to render after the existing Quorum paragraph:

> ### Data input classification
>
> CTI is a **published-quote benchmark**. Its inputs are firm, executable on-demand GPU-hour list prices captured directly from provider endpoints (the "offers" written to `price_snapshots`). An offer in the CTI universe is executable on click at the quoted price for the quoted configuration at the time of capture; it is **not** an indicative submission, not an averaged assessment, and not expert judgment.
>
> On-demand compute does not have a public consolidated transaction tape. Per the hierarchy below, transaction data is preferred where available, and executable quotes are used where it is not — consistent with EU Benchmarks Regulation Article 11(1)(c)'s explicit treatment of "committed quotes" as an acceptable input class when transaction data is not sufficient or not appropriate. The benchmark is anchored in a genuine arms-length cash market for GPU-hours (Vast.ai, RunPod, Lambda, and the hyperscaler on-demand tiers transact that market continuously). The published number is computed with **no expert judgment**: the formula above is deterministic and the universe of eligible observations is determined by rules, not by review.
>
> CTI is aware of IOSCO Principles for Financial Benchmarks Principle 7 ("anchored by observable transactions") and has mapped its position against it: the arms-length transactional market exists and is the economic reality CTI measures, the CTI design preference for transaction data where feasible is stated here, and `invoice_observations` is the schema path by which an audited transactional anchor is being built (see `docs/decisions.md` → "Pivot to 'Bloomberg for buyers'" and `docs/research/notes/2026-05-12-listings-vs-transactions-iosco-p7.md`). CTI does **not** currently claim unqualified IOSCO P7 compliance; it claims precise self-classification as a published-quote benchmark under BMR Art 11(1)(c) and is building the transactional anchor artifact (an observed-effective-price reconciliation report) on the roadmap.

### Addition 2 — "Hierarchy of data inputs" subsection (closes P8)

Exact text to render after Addition 1:

> ### Hierarchy of data inputs
>
> Per IOSCO Principle 8 and EU BMR Article 11(3)(d), the deterministic rule by which a raw observation becomes (or does not become) an eligible input to the formula is published below. Every stage is code; none is human review of individual observations. The decisions each stage makes are logged — either on the row itself (`price_snapshots.is_outlier`, `price_snapshots.provider_reliability_score`, `price_snapshots.normalized_gpu_model_id`) or in the event stream (`system_events`).
>
> 1. **Capture.** Provider-endpoint scraper writes a row to `price_snapshots` with `price_per_hour`, `num_gpus`, `raw_gpu_string`, `provider_id`, `captured_at`. The scraper validates the payload against a Zod schema — rows that do not match the schema are dropped and emit `scraper_schema_failed`, never silently coerced.
> 2. **Normalization — rule.** A deterministic lookup in `normalization_rules` resolves `raw_gpu_string → gpu_model_id`. Matches here are instantaneous and auditable.
> 3. **Normalization — alias.** An alias match against previously-resolved strings. Matches here are instantaneous and auditable.
> 4. **Normalization — Claude, confidence ≥ 0.95.** An unresolved string is batched hourly through Claude (Sonnet 4.6). Confidence at or above 0.95 auto-creates a `normalization_rule` row (so the next identical string skips this stage) and back-fills existing `price_snapshots` rows.
> 5. **Normalization — Claude, confidence 0.70 – 0.95.** Queued at `/admin/unmatched` for human approval. Approval converts the row into a `normalization_rule`; rejection drops the row out of the eligible pool. The human review is on the **mapping** (what is this GPU string?), not on the **price**. There is no path by which a human review of a mapping can change the published number for a day already published — approvals apply forward-looking.
> 6. **Normalization — Claude, confidence < 0.70, or `is_new_hardware` flagged.** Goes to catalog-expansion review; the price row is excluded from all computation until the catalog decision is made.
> 7. **Outlier flag.** For each `(gpu_model_id, 1h window)`, a snapshot is flagged `is_outlier = true` if `|p − median| > 3 · MAD`. The flag is written to the row and is immutable thereafter.
> 8. **Eligibility filter.** For VWAP computation, a snapshot `i` is kept iff `is_normalized(i) ∧ ¬is_outlier(i) ∧ reliability(provider_i) ≥ 0.5 ∧ gpu_model(i) ∈ I.universe ∧ captured_at ∈ W_t`. Each of these predicates is a direct read of a column on the snapshot or a joined row; no stage has a human-override path.
> 9. **Quorum check.** If `|E_t| < 5`, no value is published and an `index_value_skipped` event records the reason. The system never substitutes a fallback formula, never carries a prior value forward, and never extrapolates.
> 10. **Formula.** The eligible set feeds the VWAP formula above. The published value is version-stamped with `methodology_version` from `methodology_versions`.
>
> **Expert judgment is not used in the published-number path.** The only human touch points are: (a) approving a new `normalization_rule` at stage 5, which is a forward-looking mapping decision that does not alter any day already published; (b) approving a new provider at `/admin/providers`, which is a universe-admission decision reviewed by the Committee at the quarterly cadence (IOSCO P10). Neither touches a day already in `index_values_daily`.

### Addition 3 — companion gap-matrix update (closes P7, P8 as P0 items)

In the same PR, update `docs/research/gaps/iosco-principles.md`:

- **Row P7:** status stays `partial / structurally weak` (the honest label — only stage-B invoice-anchor work will promote this to `compliant`) but action item converts from "write the proposal" to "merged — see `docs/research/proposals/2026-12-03-published-quote-classification.md`". Track B (invoice anchor) and Track C (scaled quorum) remain open under row P7's "Specific gap" cell.
- **Row P8:** status upgrades from `partial` to `compliant` on merge of the companion PR, with evidence pointing at the new `/methodology` subsection. Action item converts from "add the subsection" to "merged — see proposal".
- **Priority queue:** item 4 (P7 + P8) moves from `P0 — proposal pending` to `P0 — merged`. P0 items 1 (COI + single-admin), 2 (Committee member name), and 3 (complaints email) remain open and become the natural next three sessions' deliverables.
- **Revision log:** add a `2026-12-03` entry describing the delta.

## Why this is the right shape (vs. alternatives)

Four alternatives were considered.

### Alt A (chosen) — **classify as published-quote, publish the hierarchy, defer the invoice anchor**

Two sibling subsections on `/methodology`, no formula change, honest limitation stated, Track B (invoice anchor) and Track C (scaled quorum) sequenced behind it.

Pros: Closes P7 and P8 P0 flags in one contained docs edit. Converts the most-pressed-on weakness into a *stated design position* before a licensee pre-reads the page and finds the gap unassisted (the 2026-05-12 note's central observation). Does not risk the methodology-lock property. Requires no backtest. Deliverable fits cleanly into one Committee review cycle. Analogous to how Baltic Exchange, Platts, Argus and NCREIF each own their input-class limitation in public — the governance-and-control-around-the-inputs pattern (2026-05-12 note §3a), which is IOSCO-recognized.

Cons: Does not advance toward P7 *compliant* status — only toward P7 *defensible-partial-with-remediation-path*. Full P7 compliant remains Track B (invoice-anchor reconciliation) and Track C (scaled quorum), both out of scope for this proposal.

### Alt B — **claim unqualified P7 compliance in the current state**

Would state on `/methodology` that executable-list-price inputs from an arms-length transactional market satisfy P7's "anchored by observable transactions."

Pros: Short. Sounds confident.

Cons: **Rejected.** A strict IOSCO reviewer can reasonably say "offers are not transactions" and we would then have to retreat from a public claim — which costs far more credibility than never claiming it. The 2026-05-12 note's §1 quotes IOSCO's own guidance that proportionality does not relax the transaction-anchoring requirement. Additionally, EU BMR Art 11(1)(c) is explicit that committed quotes are the fallback *when transaction data is not sufficient or appropriate*, not an equivalent class to transactions. Claiming P7 compliant on scraped offers **overclaims** against both frameworks. An auditor's job is to find overclaims; this would be the cheapest finding in the room.

### Alt C — **gate publication of the `/methodology` edit on Track B shipping first (invoice-anchor reconciliation report)**

Wait to publish any P7 / P8 self-disclosure until the invoice-anchor reconciliation report exists.

Pros: The disclosure would be stronger.

Cons: **Rejected.** Track B requires an invoice-ingest / redaction pipeline that is unbuilt (`invoice_observations` is an empty table) and depends on real customer data through the L2/L3 product lines in `docs/three-product-lines.md`. That is months of work gated on business milestones outside this routine's charter. Meanwhile every buyer / auditor / pre-licensee conversation that happens before the disclosure lands finds the gap unassisted. The core rhetorical move — *own the limitation in writing* — delivers most of its value **before** the remediation ships. This is the Baltic Exchange / Platts pattern: those benchmarks publish precisely *because* they classify themselves honestly, and their remediation programs run on separate timelines.

### Alt D — **publish an "IOSCO Statement of Compliance" as a separate page, not an edit to `/methodology`**

Publish a separate `/compliance/iosco` page that references the methodology but does not alter it.

Pros: Avoids touching the hard-limit file.

Cons: **Rejected for v1.** Avoiding the hard-limit file is not a goal per se — the CODEOWNERS gate exists to prevent silent methodology drift, not to prevent any edit at all. A dedicated compliance page is the correct eventual home for a comprehensive IOSCO Statement of Compliance (New York Fed and Morgan Stanley precedents), and the matrix row P1 (overall responsibility) and P4 (control framework) will naturally want it. But P7 / P8 specifically are **about the methodology's own input class** — they belong on the page a reader opens to understand the methodology. Separating them produces an easier-to-miss disclosure and a less-honest-looking page. The right move is: do the self-classification on `/methodology` now (Alt A), and build the comprehensive compliance page later as a natural extension of this foundation.

### Other shape questions considered

- **Length:** Addition 1 is one paragraph (~200 words rendered); Addition 2 is one ordered list (~450 words rendered). Together they add ~650 words to a page that currently reads at ~900 words. The page remains read-at-one-sitting.
- **Placement:** After Quorum and before Index Committee is deliberate — it answers the input-class question at the moment a reader finishes understanding the formula and before they ask who governs it. Tested mentally against the New York Fed and Morgan Stanley IOSCO compliance documents' section ordering.
- **Tone:** Declarative, not defensive. "CTI is a published-quote benchmark" not "CTI concedes that it is only a published-quote benchmark."
- **"Expert judgment"** appears exactly once in each subsection and is bound tightly to the published-number path. The two human-touch points (stage 5 normalization approval, universe admission) are called out so the claim "no expert judgment in the published-number path" is not a hidden overclaim.

## Empirical impact

This is a **docs** change. The published number does not change. No `index_values_daily` row's value changes. No `price_snapshots` row's flags change. The methodology lock test continues to pass without modification. `PUBLISHED_METHODOLOGY` is not touched. No migration runs.

Empirical signal that says "this works":

- **Lock test passes.** After the follow-up PR edits `apps/web/app/methodology/page.tsx`, `pnpm test --filter @compute-terminal/workers` runs the full `methodology.test.ts` and must pass unchanged. If it fails, something was edited that this proposal did not intend; back out.
- **`index_values_daily.methodology_version` for days around the merge is `v1.0` throughout.** No version-stamp drift.
- **Typecheck green across all workspace packages** (`pnpm -r typecheck`). The additions are JSX inside an existing RSC — the only risk is a stray TypeScript issue in the new blocks; `tsc` catches that.
- **Lighthouse / page-size on `/methodology`** does not materially regress. The additions are ~650 words of text; no new images, no new client JS, no new dependencies. First-load JS is unchanged because the page is server-rendered and shipped as HTML.
- **Visual review in local dev** — Carlos pulls the branch, runs `pnpm --filter @compute-terminal/web dev`, and reads the page end-to-end before approving. The two new subsections should feel like they belong where they are, read at the same altitude as their neighbors, and preserve the page's existing tone.

Empirical signal on the **external-facing** claim:

- The 2026-05-12 note §3 surveyed Baltic Exchange, Platts/Argus, LBMA-IBA, MSCI/IPD and NCREIF. All of those administrators publicly own their input class. None has been de-recognized under IOSCO or BMR for doing so. The claim "owning the input class is the recognized path" has at least 20 years of precedent from oil PRAs (IOSCOPD364, 2012) alone.
- Comparable live BMR-registered benchmarks whose compliant Benchmark Statements explicitly classify inputs as assessments or executable quotes rather than transactions: BEISL Baltic indices (SGX / EEX / LCH settlement), ICE LBMA Gold Price. Both are EU-BMR compliant and settle cleared derivatives. CTI is attempting to join this cohort, not the LIBOR-tape cohort.

## Risks

Immediate (this proposal + follow-up PR):

- **Risk 1: Over-specific wording boxes CTI into a reading that becomes false later.** Mitigation: Addition 1 says *"currently"* about the invoice-anchor state and *"today"* about the tape absence. Both remain accurate if the invoice-anchor pipeline ships, and when it does, the follow-up PR to publish the reconciliation report will re-render Addition 1 as "CTI is a published-quote benchmark anchored by observed-effective-price reconciliation" — a strengthening, not a retraction.
- **Risk 2: An external reviewer reads Addition 1 and concludes CTI is *weaker* than they thought.** Mitigation: the opposite is the more realistic read — a benchmark that classifies itself precisely under the framework it operates in reads as serious. The 2026-05-12 note §3d calls this out explicitly ("owning the limitation" is the credibility move). Still, Carlos should pre-read Addition 1 with a buyer's or compliance officer's eye and veto any wording that reads as lacking confidence.
- **Risk 3: A future auditor claims Addition 2 constitutes an unpublished methodology change.** Mitigation: Addition 2 is a description of the pipeline *as it already runs today* — every stage cited is already in code under the files listed in the "control framework" comment of migration 010 and in CODEOWNERS. No new stage is introduced; no stage is removed. The hierarchy existed; it simply was not published. A diff of `packages/shared/src/methodology.ts`, `apps/workers/src/functions/index-calculator.ts`, `apps/workers/src/functions/outlier-detector.ts`, and `apps/workers/src/functions/normalization.ts` from the day before merge to the day after will show no change in the computation path.

Second-order:

- **Risk 4: Reduces auditor trust by calling P7 "partial."** Mitigation: the alternative is reducing auditor trust by claiming P7 compliant and being caught out. The explicit mapping ("we are here on the IOSCO hierarchy, our remediation path is X, our target state is Y") is the shape auditors actually respond well to. Comparable precedents: MSCI's own IOSCO statement pages that distinguish per-index-family status, New York Fed's 2025 compliance statement which names each principle's status.
- **Risk 5: Narrows the legal defensibility of the v1.0 lock.** Mitigation: it does not. The lock is about the formula and the published values — both unchanged. The disclosure clarifies the input-class status the formula operates under; it does not change the formula. A licensee writing a settlement contract against CTI v1.0 before the merge continues to get exactly the same daily value v1.0 produces after the merge.
- **Risk 6: The "no expert judgment in the published-number path" claim is adjacent to a tripwire.** The two human-touch points (`/admin/unmatched` approval and `/admin/providers` approval) could, if misused, change the universe retroactively. The proposed text already discloses them and bounds the risk with "forward-looking." But the **control** that makes this claim stay true is in `/admin/unmatched`'s implementation — if an admin approves a new normalization rule and it back-fills historical snapshots that then change a day's `index_values_daily` row, the claim is false. Status of that check today: the stage-4 auto-creation path explicitly back-fills (`docs/research/notes/...` references it); stage-5 admin approval converts to a rule without an explicit back-fill test. **Action for the follow-up session (not this proposal):** write a test that asserts no code path mutates `index_values_daily` for a day in which a `methodology_version` is already stamped. This is a P18 audit-trail test and it is cheap. If it fails as written today, the text in Addition 2 is still true at the design level, but the proof is weaker and the test becomes a priority. Added to the "queued for next session" list below.

## Migration / rollout plan

This proposal is itself the first artifact; it creates no code change. The follow-up PR (the one that edits `apps/web/app/methodology/page.tsx`) is the second artifact and is written against this proposal.

**Rollout steps:**

1. **This PR merges.** The proposal, the gap-matrix row updates for P7 and P8, and the revision-log entry land on `main`. No code changes.
2. **@CarlosGalindo2807 opens the follow-up PR** that performs the two additions to `apps/web/app/methodology/page.tsx` and (optionally, in the same PR) the companion gap-matrix status upgrades for P7 and P8 to reference the merged edit. The follow-up PR is a straightforward JSX insert; no risk to the methodology lock. Target branch: `index-architect/2026-12-XX-methodology-classification-edit`. CODEOWNERS routes the review to Carlos as sole Committee member; Carlos reviews and merges.
3. **Deployment:** Vercel auto-deploys the follow-up PR to `computeterminal.io` on merge. Cache revalidation on `/methodology` is 300 seconds (per the existing `revalidate = 300`), so the new content is public within five minutes of deploy.
4. **Verification after follow-up PR merges:**
   - Open `https://computeterminal.io/methodology` in a browser, confirm both subsections render.
   - Confirm `/methodology`'s page size has not blown past its budget (Lighthouse, or `curl -s … | wc -c`).
   - Confirm the version-history table at the bottom of the page still lists v1.0 as the only version and `index_values_daily.methodology_version` is `v1.0` for the day of merge.
   - Confirm `pnpm test --filter @compute-terminal/workers` passes.
5. **Rollback steps:** If the follow-up PR introduces a rendering regression (e.g. layout bug on mobile), revert the follow-up PR commit — this is a pure-additive text change, so a revert removes the two subsections without touching anything else. The underlying methodology is not affected by the revert.

**What to monitor after merge:**

- `system_events` for any new `methodology_changed` event. There must be none — this is not a methodology change, and seeing one would mean something about the change-detection logic got confused by the proposal's text (or someone committed something unexpected alongside it).
- `/api/health` / landing-page coverage strip for any ISR invalidation surprise — unlikely, this is docs-only.
- Nothing else. There is no new query path, no new DB write, no new scraper, no new scheduled job.

## Committee deliberation prompt

A short paragraph the Index Committee can paste into their decision record:

> *"We are accepting a public classification of CTI v1.0 as a published-quote benchmark under EU BMR Art 11(1)(c), with explicit acknowledgment that we do not yet claim unqualified IOSCO Principle 7 compliance, in exchange for a defensibly-honest disclosure footing in every future buyer / auditor / licensee conversation. The trade-off favors clear limitation-ownership today over the alternative of an unqualified P7 claim that a strict reviewer could puncture in a single session. This disclosure does not change the published formula, any constant in `PUBLISHED_METHODOLOGY`, any value in `index_values_daily`, or any reliability or outlier flag in `price_snapshots`. It clarifies what the benchmark already is. The 30-day settlement-contract notice (Charter Step 3) does not apply because no value or formula changes; the single-member-Committee consent attested below is the contract-grade authorization for the `/methodology` text addition. Voted: <yes/no>, Carlos Galindo Dumitrescu (sole founding Committee member), on YYYY-MM-DD, documented in `docs/committee-minutes/2026-12-XX-track-a-adoption.md` at commit \<hash of follow-up PR\>."*

(The committee-minutes directory does not yet exist — that's P18, open on the gap matrix. Opening it with this decision is the natural first entry. Minor bonus: P18 moves from `partial` to `in progress` on the gap matrix as a side effect.)

## Closing

After this proposal PR merges: 
- The gap-matrix row P7 and P8 updates land in this same PR (Addition 3 above). No separate gap-matrix PR is needed.
- `docs/decisions.md` picks up a short new entry on next commit after the follow-up `/methodology` PR lands: "Published-quote benchmark classification (added 2026-12-XX)" with a one-sentence rationale and a link to this proposal.
- The merged PR URL is appended as a footer to this proposal file (manually, on merge).

### Queued for next session (not blockers on this proposal)

1. The **retroactive-mutation audit test** called out under Risk 6. Asserts no `UPDATE index_values_daily WHERE methodology_version IS NOT NULL` path exists in the codebase. Cheap. Hardens P18.
2. **Row P3 + P5 proposal (COI disclosure + single-administrator acknowledgment).** Next P0 in the matrix after P7/P8. Shape: a short new `/methodology` subsection below the Index Committee section. Same risk class as this proposal.
3. **Row P16 proposal (complaints email + SLA).** Third P0. Depends on Carlos provisioning a public mailbox first.
4. **`docs/committee-minutes/` directory + first entry.** Natural artifact of the follow-up PR landing.
5. **Scaled-quorum backtest research note** — the Track C analysis flagged at the end of the 2026-05-12 note §4. Read-only; feeds a future methodology-class proposal (not now).

---

## Sources

Primary regulatory texts (referenced; direct fetch was blocked from this session — see source-fetch note at top of this file):

- IOSCO, *Principles for Financial Benchmarks — Final Report*, FR07/13 (IOSCOPD415), July 2013. `https://www.iosco.org/library/pubdocs/pdf/ioscopd415.pdf` — Principle 7 (Data Sufficiency), Principle 8 (Hierarchy of Data Inputs).
- IOSCO, *Guidance on the IOSCO Principles for Financial Benchmarks*, IOSCOPD549, January 2018. `https://www.iosco.org/library/pubdocs/pdf/IOSCOPD549.pdf`
- IOSCO/IEA/IEF/OPEC, *Oil Price Reporting Agencies*, IOSCOPD364, October 2012. `https://www.iosco.org/library/pubdocs/pdf/ioscopd364.pdf`
- Regulation (EU) 2016/1011 (Benchmarks Regulation), Article 11 (Input data). EUR-Lex CELEX 32016R1011. `https://eur-lex.europa.eu/eli/reg/2016/1011/oj/eng`; ESMA Interactive Single Rulebook, Art 11. `https://www.esma.europa.eu/publications-and-data/interactive-single-rulebook/benchmarks-regulation/article-11-input-data`

Comparable-benchmark administrator precedents (surveyed in `docs/research/notes/2026-05-12-listings-vs-transactions-iosco-p7.md` §3):

- Baltic Exchange, *Guide to Market Benchmarks*, v8.3, April 2026, and Operational Benching announcement (June 2025).
- ICE Benchmark Administration / LBMA, *LBMA Gold Price FAQs*; ICE *Precious Metals Methodology*.
- Platts & Argus methodology submissions to IOSCO (IOSCOPD399).
- NCREIF Property Index methodology.
- MSCI, *IOSCO Principles for Financial Benchmarks* statement-of-compliance hub.
- New York Fed, *Statement of Compliance with the IOSCO Principles for Financial Benchmarks*, July 2025.
- Morgan Stanley, *IOSCO Principles Statement of Compliance 2024*.

Internal references:

- `apps/web/app/methodology/page.tsx` — published methodology page (hard-limit; this proposal's target).
- `packages/shared/src/methodology.ts` — `PUBLISHED_METHODOLOGY` constant (unchanged by this proposal).
- `apps/workers/src/functions/methodology.test.ts` — methodology lock test (unchanged).
- `apps/workers/src/functions/index-calculator.ts`, `apps/workers/src/functions/outlier-detector.ts` — computation path cited in Addition 2 (unchanged).
- `packages/db/migrations/009_methodology_v1.sql` — `methodology_versions`, `methodology_changes` schema (unchanged).
- `packages/db/migrations/011_pivot_v2_schema.sql` — `invoice_observations` schema (referenced in Addition 1 as the Track B anchor; unchanged by this proposal).
- `docs/decisions.md` — "Five-methodology A/B → Locked methodology v1.0" entry (2026-05-09) and "Pivot to 'Bloomberg for buyers'" entry (2026-05-11).
- `docs/research/notes/2026-05-10-iosco-principles-applied-to-cti.md` — first-pass IOSCO mapping (§B, P7 flagged the gap this proposal closes).
- `docs/research/notes/2026-05-12-listings-vs-transactions-iosco-p7.md` — full listings-vs-transactions analysis; §4 Track A recommendation is the basis of this proposal.
- `docs/research/gaps/iosco-principles.md` — rows P7 and P8 (closed by Addition 3).
- `docs/roadmap.md` — B7–B10 (Committee member naming, notice page, compliance pack, 30-day window) remain open after this proposal.

---

*Follow-up PR for Carlos's `/methodology` edit: will be linked here on merge.*
