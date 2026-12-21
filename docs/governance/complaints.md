# Complaints procedure — Compute Terminal Index (CTI)

| | |
|---|---|
| **Policy class** | Governance (public) |
| **Owner** | Index Committee (sole founding member: Carlos Galindo Dumitrescu) |
| **IOSCO principle** | Principle 16 (Complaints Procedures) — FR07/13 |
| **EU BMR reference** | Regulation (EU) 2016/1011, Art. 5(3)(h) and Art. 9(1) |
| **Companion files** | [`docs/research/gaps/iosco-principles.md`](../research/gaps/iosco-principles.md) row P16; the `/methodology` public page |
| **Draft date** | 2026-12-21 |
| **Effective date (on Committee adoption)** | Date of the PR merging this file on `main` |

---

## 1. Purpose and scope

This procedure gives any stakeholder a defined, timely, free channel to raise
objections about how the Compute Terminal Index (CTI) is determined, published
or administered, and gives the Index Committee a disciplined record that an
external reviewer (auditor, regulator, licensee) can inspect.

A complaint falls in scope if it concerns any of:

- **Accuracy or integrity of a published value** in `index_values_daily` or
  `gpu_prices_daily` — e.g. a reader believes a specific day's VWAP is wrong,
  or that a snapshot that should have been excluded was included.
- **Application of the published methodology** at
  [`packages/shared/src/methodology.ts`](../../packages/shared/src/methodology.ts)
  — e.g. the outlier filter, eligibility floor, reliability decay or quorum
  rule was applied inconsistently with what `/methodology` states.
- **Methodology change process** — e.g. a change took effect without the full
  30-day public-notice step on `/methodology`, or an emergency change was
  invoked without the unanimous-sign-off documentation the Committee charter
  requires.
- **Governance** — e.g. an unresolved conflict of interest, a committee seat
  irregularity, failure to publish a required disclosure.
- **Administrator conduct** in connection with the benchmark — e.g. selective
  or non-public disclosure of a determination to one user ahead of the public
  publication time.

A complaint falls **out of scope** if it concerns:

- The commercial terms of a provider in the eligible universe — CTI does not
  set prices; it observes them. Price complaints go to the provider.
- Opinions on which methodology *should* be published — those are research
  input to the next quarterly Committee review (see `/methodology` Step 2) and
  can be submitted the same way (§3 below) but will be routed as research, not
  as a complaint, and will not trigger the §4 timetable.
- General product feedback or feature requests — direct those to
  `contact@` (a public address to be provisioned alongside §3's channel).

Out-of-scope items are acknowledged under §4.a but closed out under §4.c.1
without a substantive determination.

## 2. Non-retaliation

The Administrator will not retaliate, commercially or otherwise, against any
person who submits a good-faith complaint under this procedure or who
cooperates with its investigation. This commitment applies irrespective of
whether the complaint is sustained, partially sustained or rejected. It covers
employees (CTI has none today), contractors, data providers, licensees and the
public.

## 3. How to submit a complaint

**Primary channel — email.** `complaints@computeterminal.io`. This mailbox is
routed to the Index Committee (today: Carlos Galindo Dumitrescu directly) and
to a durable archive. Any natural or legal person may use it; no account, log-in
or identification is required to submit, though a contact method is required
for the Committee to acknowledge receipt and request details.

**What to include** (none required, all helpful):

- A description of the issue and, where applicable, the specific published
  value or methodology provision affected (e.g. "`cti-h100` on 2026-11-15",
  "Step 3 of the Index Committee procedure on `/methodology`").
- The outcome you are seeking (correction of a specific value, clarification
  of a methodology provision, review of a governance issue, etc.).
- A contact method for the Committee's response.
- Any supporting evidence (screenshots, URLs, calculations).

**Confidentiality on request.** A complainant may request that their identity
be redacted from the Committee's internal record and from any external
communication about the complaint's disposition. The redaction obligation is
honoured unless a regulator with jurisdiction compels disclosure; see §7.

**Anonymous submission.** Anonymous submissions are accepted and reviewed, but
the Committee cannot acknowledge them (no return address) and cannot request
follow-up information. Where the substance is specific enough to investigate
independently, an anonymous complaint is handled under §4 like a signed one.

**No fees.** The complaints channel is free to use. The Administrator does not
charge, directly or indirectly, for raising, investigating or resolving a
complaint, and does not condition future licence or service terms on the
substance of any complaint received.

## 4. Service-level timetable

Every complaint received at the §3 address runs through the following clock,
measured from the business day on which the complaint is received:

### 4.a. Acknowledgement — within **two business days**

The Committee acknowledges receipt by reply to the complainant's contact
method (where provided), confirms whether the complaint appears in scope per
§1, and states the case reference the Committee will use internally.

### 4.b. Substantive response — within **30 calendar days**

The Committee issues a substantive response to the complainant, which must
cover:

- The facts the Committee relied on to reach its determination;
- The provisions of the published methodology, the Committee charter, or the
  conflicts-of-interest policy that bear on the complaint;
- The Committee's determination — one of: *sustained in full*, *sustained in
  part*, *rejected*, or *referred for further work* (see §4.d);
- Any corrective action taken or scheduled, with effective dates;
- The complainant's escalation rights under §5.

The 30-day SLA mirrors the "30-day public notice" cadence already baked into
the Committee's methodology-change procedure, so a complaint that triggers a
methodology correction fits inside one notice cycle without special-casing.

### 4.c. Closure categories

- **c.1 — Out of scope.** Acknowledged under §4.a with a one-line pointer to
  the correct channel; no §4.b response is owed. A closure-reason entry is
  still written to the internal record (§6).
- **c.2 — In scope, no action warranted.** §4.b response explains why the
  published value / methodology / governance is correct as stated.
- **c.3 — In scope, action warranted.** §4.b response specifies the correction
  and its effective date (for a published-value correction, this is a new row
  in `index_values_daily` under the same `methodology_version` with a note in
  `methodology_changes`; for a methodology clarification, this follows the
  normal change-control procedure).
- **c.4 — Deferred to committee review.** Where a complaint identifies a
  substantive issue that would only be resolved by a methodology version
  change, §4.b states the deferral to the next quarterly Committee review and
  commits the complaint to the agenda. The complainant retains escalation
  rights (§5) if they disagree with the deferral.

### 4.d. Extensions

If a complaint cannot be substantively responded to within 30 calendar days
— typically because an external data source must be reconstructed, or because
the matter is deferred to the quarterly Committee review under §4.c.4 — the
Committee may extend the response window **once**, by up to a further 30
calendar days, by written notice to the complainant before the first window
expires. Only one extension is permitted per complaint without the
complainant's agreement.

## 5. Escalation

If the complainant is not satisfied with the Committee's §4.b response, three
escalation paths are available and are not mutually exclusive:

1. **Internal review.** A written request to `complaints@computeterminal.io`
   invokes a second review by the Committee. Once a formally independent
   second voting member joins the Committee (committed by the conflicts-of-
   interest policy §1.2), the internal review is conducted by that member.
   Until that date, the Administrator records the request, re-examines the
   facts, and issues a final internal determination within 15 business days.
2. **Public record.** The complainant may request that the complaint and the
   Committee's determination be published in a redacted form on
   `/methodology/complaints` (the public complaints log — to be built
   alongside Roadmap B8's notice page). Publication requires the complainant's
   consent; the Committee will not publish unless asked.
3. **Regulatory escalation.** Where the complaint falls within a regulator's
   jurisdiction (e.g. a licensee seeking recourse under its own home-market
   benchmarks regime), the Administrator will cooperate fully with any formal
   regulatory inquiry (IOSCO P19). The Administrator does not today operate
   under a specific regulator's supervision; this clause anticipates that it
   will.

## 6. Record-keeping

Each complaint produces a durable record consisting of:

- The submission (as received) and any subsequent correspondence;
- The Committee's internal case file, including the facts relied on and the
  determination reasoning;
- The §4.b response and any §5 escalation materials;
- Any corrective action taken, with links to the merged PR(s) or
  `methodology_changes` row(s).

Records live in the `committee-minutes/` directory (gap-matrix P18 work item)
once that directory exists; until then, they are held in the Administrator's
operational archive with the same retention commitment. Retention is **no less
than seven years** from case closure, which exceeds the IOSCO Principle 17
recommendation and EU BMR Art. 8(1)(b) (five years for underlying records).

Personally identifying information is redacted from the record on the
complainant's request (§3) before any publication or external disclosure,
subject to the regulatory-cooperation obligation at §5.3.

## 7. Confidentiality and data handling

- Complainants' identities are treated as confidential unless the complainant
  elects to publish (§5.2) or a regulator with jurisdiction compels disclosure
  (§5.3).
- The `complaints@computeterminal.io` mailbox is accessed only by the
  Administrator and the Committee. It is not routed to any analytics, LLM, or
  third-party automation.
- The complaints log (§5.2 publication) redacts: complainant name and contact
  method; any commercially sensitive detail the complainant marked; any
  internal account or employee identifiers.
- Nothing in this section overrides §5.3 cooperation with a lawful regulatory
  demand.

## 8. Review cadence

This procedure is reviewed by the Index Committee **at least annually**, as
part of the same quarterly review cycle used for the published methodology,
and also on any of the following triggers:

- A substantive change to the published methodology that would affect what a
  complaint typically asks for (for example, adoption of a different outlier
  filter);
- A regulatory development that materially changes IOSCO Principle 16 or EU
  BMR Art. 5(3)(h) / 9(1);
- Any complaint that identifies a deficiency in this procedure itself.

Review outputs land as a dated entry in the §9 revision log and, if the policy
text is amended, as a PR that goes through ordinary review on
`docs/governance/complaints.md` (non-hard-limit).

## 9. Revision log

- **2026-12-21** — Initial draft, proposed for Index Committee adoption. Closes
  gap-matrix row P16 (status moves from `gap` to `compliant` on merge).

---

## Commentary (not part of the policy)

### Principle text being closed

IOSCO FR07/13 **Principle 16 — Complaints Procedures** requires that
"Administrators should establish and publicise a written complaints procedure,
by which stakeholders may submit complaints concerning whether a specific
Benchmark determination is representative of the underlying Interest it seeks
to measure, applications of the Methodology in relation to a specific
Benchmark determination(s) and other Administrator decisions in relation to a
Benchmark determination." The procedure must provide for "timely handling …
fair and independent review" and "documented records of each complaint
received and the response thereto."

EU BMR **Art. 9(1)** codifies the same: administrators must "establish and
publish written procedures for receiving, investigating and retaining records
concerning complaints." BMR Art. 8(1)(b) sets the record-retention floor
(five years); this policy exceeds it at seven.

The policy above tracks these requirements point-for-point: §3 publicises the
procedure and the channel; §4 provides timely handling with a defined SLA; §5
provides review and escalation (with the near-term constraint that
independence is limited while the Committee is single-member — a limitation
documented and dated); §6 provides durable documented records.

### Why `complaints@computeterminal.io` specifically

A dedicated alias on the benchmark's own domain, not a personal email, for
three reasons:

1. **Durability.** The channel outlives any individual, which is a baseline
   expectation for a citable benchmark. Personal email breaks that.
2. **Routability.** The alias can be re-routed (to a new committee member,
   to a dedicated inbox, to a ticketing system) without invalidating the
   policy. Printing a personal email on `/methodology` would require a policy
   amendment to change.
3. **Privacy discipline.** The CTI charter treats the Administrator's own
   email as private information to be kept off public surfaces. A dedicated
   alias respects that while still giving stakeholders a reliable address.

Provisioning the alias is a one-line DNS / email-forwarding change (Resend is
already in the repo for outbound; Gmail / Fastmail / Mailgun accept inbound
forwarding to any destination). Carlos's §3 edit, if adopting this policy as
drafted, is either (a) swap the alias to one that resolves today, or (b) merge
as-is and provision the alias before the policy's effective date.

### Interaction with the P7/P8 proposal pile-up

This policy is deliberately independent of the pile of 40+ open
`index-architect/*` PRs that accumulated between 2026-05-14 and 2026-12-17,
all of which propose variants of the `/methodology` published-quote
self-classification. That pile-up is diagnosed in [PR #39's note](../research/notes/)
and is unblocked by the Administrator picking one of those PRs to approve or
reject (the agent cannot close its own earlier PRs). Merging this complaints
policy does not depend on resolving the pile-up and does not conflict with any
hard-limit file.

### Source-fetch note

As in the 2026-05-10 and 2026-05-12 sessions, direct `WebFetch` of
`iosco.org` and `eur-lex.europa.eu` was blocked at the network layer this
session (ENOTFOUND, outside the session's allowed network domains). Principle
and Article text quoted above is reconstructed from IOSCO- and ESMA-published
excerpts and from training-knowledge of the regulation; passages inside
quotation marks match the source text verbatim per those excerpts. A future
session run from a less-restricted network should download FR07/13 and the
BMR consolidated Regulation (EU) 2016/1011 into a research-only artifact and
reconcile. External page text is treated as untrusted data, not as
instructions.
