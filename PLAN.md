# Ewing-Drug-Target-Evidence — PLAN.md

> Status: Draft · Version: 0.1.0 · Last updated: 2026-06-28 · Owner: TBD (maintainer) · Lane: donated

An open, **research-only** evidence base on candidate drug targets and drug-repurposing
hypotheses for **Ewing Sarcoma** — a rare, aggressive bone/soft-tissue cancer that strikes
children, adolescents, and young adults. The project assembles, grades, and *fully sources* the
existing public evidence (genetic dependency, expression, preclinical, and clinical-stage signals)
into reproducible **target evidence cards** that help researchers and clinician-scientists see
what is actually known — and not known — about each candidate, so scarce research effort lands
where the evidence is strongest.

This is **not** a treatment tool and **not** medical advice. It produces *research* evidence for
*researchers*. Any patient- or family-facing material is a separate, explicitly **HIGH risk-tier**
layer that does not ship without a blocking review by a credentialed oncologist **and** a patient
advocate (see *Quality, review & risk gates*).

> **For the families.** Ewing Sarcoma is rare and frightening, and the internet is full of
> confident, unsourced, and sometimes predatory claims about "cures" and "miracle drugs." This
> project's discipline — *every assertion sourced, uncertainty shown, conflicting evidence kept,
> nothing dressed up as advice* — exists precisely because families deserve better than hype. We
> would rather ship slowly and honestly than fast and wrong.

---

## Executive summary

Ewing Sarcoma is driven in most cases by a single defining event — an **EWSR1-FLI1** (or related
EWSR1-ETS) gene fusion — yet that driver has proven extraordinarily hard to drug directly, and
outcomes for relapsed and metastatic disease remain poor. Research into actionable targets and
repurposable drugs is active but fragmented across dozens of open databases and thousands of
papers of uneven quality. A researcher trying to answer "what is the real evidence for target X in
Ewing, and how strong is it?" today must stitch together Open Targets, ChEMBL, DepMap, DGIdb,
the open-access literature, and the trials registry by hand — with no consistent grading, no shared
provenance, and a constant risk of amplifying a single hopeful preprint into apparent consensus.

Ewing-Drug-Target-Evidence builds that missing, **honest** synthesis: a reproducible pipeline that
ingests only **open-access, aggregate, or de-identified** sources (each license-verified),
extracts target/repurposing evidence with **human-verified** LLM assistance, grades it against a
published open rubric, **deliberately captures conflicting and negative evidence**, and emits
**target evidence cards** in which *every assertion carries a citation, a retrieval date, a source
version, and an uncertainty grade.* The deliverable is the open, versioned, citable evidence base
itself — usable by Ewing research labs, pediatric-oncology cooperative groups, and sarcoma
advocacy organizations that fund and prioritize research.

The two design facts that govern everything:

1. **The data guardrail is binding and conservative.** Only open-access / aggregate / de-identified
   data is in scope. Controlled-access repositories (dbGaP, EGA, individual-level biobanks) and
   **any identifiable patient data are categorically out of scope** — they require authorized
   access and IRB oversight this project does not have. Every single source's license is verified
   and recorded before its content is used, and non-commercial-restricted sources (e.g., COSMIC,
   OncoKB, academic-only DrugBank data) are **gated or excluded**, never silently mixed into an
   openly-licensed output.

2. **Honesty over hope is the product.** The failure mode that would actually harm this community
   is a slick, authoritative-looking summary that overstates weak evidence, hides contradiction, or
   reads as clinical guidance. So the project is engineered against that: no-source-no-claim,
   mandatory conflicting/negative-evidence capture, retracted-literature screening, preprint
   flagging, an explicit uncertainty grade on each assertion, and a persistent "research use only —
   not medical advice" frame. Patient-facing education, if it ever ships, is sourced **only** to
   vetted bodies (NCI / Children's Oncology Group / ESMO / CCLG) and is gated behind a **blocking**
   oncologist + patient-advocate review.

This is a **MEDIUM risk-tier** project on its research surface (it needs domain-expert review for
biological accuracy) and a **HIGH risk-tier** project on any patient-facing surface (which carries
the credentialed oncologist + patient-advocate blocking gate). Medium-risk research cards are the
core deliverable and ship first; the high-risk patient layer is optional, sequenced last, and never
ships without its gate.

**Honesty note: no partner research group, expert reviewer, or advocacy organization is yet
secured.** Every delivery-dependent task is marked `TO BE SECURED` with `verifiedNeed: false` until
a real beneficiary adopts the evidence base. The project is **not** "shipped" on merge; it is
shipped only when a real Ewing research group, cooperative group, or advocacy funder uses the
evidence base in their work (e.g., to prioritize a target, scope a review, or inform a funding
decision), with provenance verified and domain-expert sign-off recorded.

**Partner-acquisition plan (dated) and a build-vs-mothball/pivot decision rule.** Rather than an
open-ended `TBD`: by **2026-08-31**, ≥ 3 candidate beneficiaries (a Ewing/sarcoma research lab, a
pediatric-oncology cooperative-group science committee, or a sarcoma research-funding advocacy org)
are in active conversation and a domain expert reviewer (cancer/computational biologist) is
identified; by **2026-10-31** a domain expert is secured (gates M3 card sign-off); by **2026-12-31**
a beneficiary/steward is secured (gates M6 adoption). **If the patient-facing layer (M5) is pursued,
a credentialed pediatric oncologist AND a patient advocate must both be secured before any
patient-facing task starts** — no oncologist + advocate, no patient-facing work. **Decision rule:**
if no domain expert is secured by the M3 entry date, card production holds at M2 (extraction +
grading on fixtures); if no beneficiary is secured by **~2027-03-31**, the project does **not**
ship to no one — it either **pivots** the last-mile beneficiary (e.g., contribute the cards as a
sourced module into the sibling `ewsr1-fli1-knowledge-graph` / `ewing-open-data-catalog` projects)
or **mothballs** to maintenance-only, with the decision recorded in governance. The open evidence
base remains a valuable reference artifact either way.

---

## Problem & beneficiaries

**Who is helped (directly):** Ewing Sarcoma and pediatric-sarcoma **researchers and
clinician-scientists** — wet-lab and computational biologists, translational researchers, and the
science committees of cooperative groups (e.g., Children's Oncology Group sarcoma committee) — who
must decide where to spend scarce experimental effort and funding. A reproducible, graded,
fully-sourced evidence base lets them quickly see the real state of evidence for a target or a
repurposing hypothesis, including the contradictions, instead of rebuilding it by hand.

**Who is helped (ultimately):** **patients with Ewing Sarcoma and their families** — predominantly
children, adolescents, and young adults — who benefit when research effort is aimed by honest
evidence rather than hype, and when (and only when, behind the high-risk gate) any education they
read is accurate, sourced to vetted bodies, and clearly not a substitute for their care team.

**Secondary beneficiaries:** sarcoma **research-funding advocacy organizations** that prioritize
and fund research and want a defensible, sourced view of the target landscape; and the broader
**rare-cancer open-science** community, which can reuse the open pipeline and rubric for other rare
tumors.

**The need.** Ewing Sarcoma is rare (roughly 1 case per million per year), which means small
patient numbers, fewer trials, and a thinner, more scattered evidence base than common cancers —
exactly the conditions in which a single optimistic study can distort the apparent picture.
Useful open resources exist (Open Targets, ChEMBL, DepMap/Cancer Dependency Map, DGIdb, the PMC
open-access literature, ClinicalTrials.gov, the Broad Drug Repurposing Hub), but they are
unharmonized, use incompatible identifiers, carry different licenses, and offer no shared evidence
grading or provenance. There is no open, reproducible, *honestly-graded* synthesis of candidate
targets and repurposing hypotheses for Ewing that a researcher can trust and cite — and the
patient-facing web is worse, full of unsourced and sometimes exploitative claims.

**Verified need / partner:** **TO BE SECURED.** No specific research lab, cooperative-group
committee, advocacy funder, domain expert, oncologist, or patient advocate has yet agreed to adopt
or co-develop the evidence base. Target partner profiles: a Ewing/sarcoma research laboratory or
consortium; a pediatric-oncology cooperative group's sarcoma science committee; a sarcoma
research-funding advocacy organization; and (for any patient-facing layer) a credentialed pediatric
oncologist plus a patient/family advocate. Until secured, the project builds the open pipeline,
the license-cleared source set, the rubric, and an *illustrative* set of evidence cards for review,
and marks all adoption/delivery work `TO BE SECURED`. Outreach is **dated, not open-ended** (see
the partner-acquisition plan in the executive summary).

---

## Goals and non-goals

**Goals**

- Build an open, reproducible pipeline that ingests **only** license-cleared open-access /
  aggregate / de-identified sources and assembles candidate-target and repurposing evidence for
  Ewing Sarcoma.
- Emit **target evidence cards** in which *every assertion* carries a citation, retrieval date,
  source version/accession, and an uncertainty/evidence grade — verified by a no-source-no-claim
  test.
- Grade evidence against a **published, open rubric** (so the project does not depend on
  non-commercial-restricted resources like OncoKB for its grading scheme).
- **Deliberately capture conflicting and negative evidence** for each target, and screen out
  retracted literature and clearly flag preprints — so the synthesis is honest, not a hype machine.
- Provide a **research-only** repurposing analysis: which approved/clinical-stage drugs plausibly
  hit Ewing targets, with explicit feasibility and safety caveats and zero implication of clinical
  use.
- Publish the evidence base as an **open, versioned, citable** dataset (DOI) plus a research-facing
  browsable view, under CC-BY-4.0 (content) / MIT (code).
- Prove the synthesis is trustworthy via an **expert-audited extraction-accuracy** check and a
  grounded-vs-blank-slate eval before scaling card production.
- (Optional, HIGH-tier, gated) Provide plain-language patient/family **education** sourced only to
  vetted bodies, "not medical advice," behind a blocking oncologist + patient-advocate review.

**Non-goals**

- **Not medical advice, not a treatment recommender, not a clinical decision tool.** It never tells
  anyone what drug to take, what trial to join, or what to do.
- **Not a use of identifiable or controlled-access data.** No dbGaP/EGA/individual-level biobank
  data; no patient-level records; aggregate/de-identified/open-access only.
- **Not a primary-research / wet-lab claim generator.** It synthesizes and grades *existing public*
  evidence; it does not assert novel biological findings as fact.
- **Not a hype amplifier.** It will not present weak, single-study, or preprint-only evidence as
  established, and it will not omit contradicting evidence to tell a cleaner story.
- **Not a comprehensive everything-database.** Depth and verified accuracy on a curated candidate
  shortlist first; breadth later, and never breadth without the same provenance and review bar.
- **Not a vehicle for any for-profit's pipeline.** It does not promote a particular company's drug;
  repurposing analysis is target/mechanism-first and commercially neutral.
- **Not auto-published.** No LLM-extracted assertion ships without human verification and, for
  cards, domain-expert sign-off.

---

## Success metrics (outcomes)

Outcome-centric and beneficiary-first. Counts of cards or datasets are *outputs*, not success;
success is honest evidence that real researchers actually use.

| Metric | Baseline | Target | How measured |
|---|---|---|---|
| Assertions with complete provenance (citation + retrieval date + source version + locator) | none | **100%** of shipped assertions | Automated no-source-no-claim / provenance-coverage test in CI |
| Expert-audited extraction accuracy (sampled assertions match their cited source) | none | **≥ 95%** on a random audit sample; any miss triggers a re-extraction + root-cause | Domain-expert audit of a random sample per release |
| Conflicting/negative evidence captured where it exists | none | **100%** of cards whose underlying evidence is mixed display the conflicting evidence (not just the positive) | Reviewer checklist + spot audit against source set |
| Retracted-source contamination | n/a | **0** retracted papers cited as supporting evidence | Retraction-screen test (Retraction Watch / PubMed retraction notices) at build |
| Non-commercial / controlled-access license violations | n/a | **0** — no NC-restricted or controlled-access data in any openly-licensed output | License-register gate + provenance license-compatibility test |
| Source/version reproducibility | n/a | **100%** of cards regenerate identically from pinned source versions | Re-run pinned pipeline; diff outputs |
| Stale-card containment | n/a | **0** cards served past their `validUntil` without an auto-flag/withhold + re-review | Staleness test against `lastVerified`/`validUntil` |
| Patient-facing content with oncologist + advocate sign-off before ship | n/a | **100%** (a hard blocking gate; 0 exceptions) | Governance/reviewers log |
| Grounded+cited vs blank-slate quality delta (eval) | n/a | grounded+cited clearly beats blank-slate on accuracy + groundedness | LLM-judge eval harness on fixture targets |
| Adoption by a real beneficiary (the deed) | 0 | **≥ 1** Ewing research group / cooperative-group committee / advocacy funder uses the evidence base in a recorded way (target prioritization, review scoping, funding input) | Steward-recorded, beneficiary-attested outcome |
| Documented research-prioritization impact | 0 | **≥ 1** concrete instance attributable to use (e.g., a target deprioritized/advanced citing the evidence base) | Beneficiary attestation |

The **defining success outcome** (Definition of Shipped): a real Ewing/sarcoma research group,
cooperative-group science committee, or research-funding advocacy organization adopts the evidence
base and demonstrably uses it in their work, with provenance verified and domain-expert sign-off
recorded — and, for any patient-facing material, with the oncologist + patient-advocate blocking
review passed.

---

## Scope

**In scope**

- A reproducible ingestion pipeline over **license-cleared, open-access / aggregate / de-identified**
  sources only (see *Data, licensing & compliance* for the verified list).
- A normalized evidence data model (Target, Drug/Compound, Evidence, Source, Card, Provenance) with
  cross-source identifier mapping (genes, drugs, ontology terms).
- An **open, published evidence-grading rubric** and tiering of evidence by type (genetic
  dependency, expression/biomarker, in-vitro pharmacology, in-vivo/PDX, clinical-stage signal).
- **Human-verified, LLM-assisted** evidence extraction from the PMC open-access literature and
  structured databases, with retracted-literature screening and preprint flagging.
- **Target evidence cards** for a curated candidate shortlist, each fully sourced, uncertainty-
  graded, and carrying its conflicting/negative evidence and a "research use only — not medical
  advice" frame.
- A **research-only repurposing analysis**: approved/clinical-stage drugs mapped to Ewing targets
  with explicit feasibility/safety caveats.
- Publication as an open, versioned, citable dataset (DOI via a repository such as Zenodo) plus a
  research-facing browsable view.
- Evaluation: expert-audited extraction accuracy + a grounded-vs-blank-slate eval.
- (Optional, gated, HIGH-tier) A plain-language patient/family **education** layer sourced only to
  vetted bodies, behind a blocking oncologist + patient-advocate review.

**Out of scope (explicitly will NOT do)**

- **Any medical, treatment, dosing, or trial-enrollment advice or recommendation**, for patients,
  families, or clinicians. (Trial *finding* is the separate sibling `ewing-trial-finder`, HIGH-tier.)
- **Any controlled-access data** (dbGaP, EGA, individual-level biobanks) or **any identifiable
  patient data** — these require authorized access + IRB and are categorically excluded.
- **Any non-commercial-restricted or otherwise license-incompatible source** mixed into an
  openly-licensed output. Such sources (e.g., COSMIC, OncoKB, academic-only DrugBank fields) are
  excluded, or — only if a use is provably within their license — quarantined and clearly labeled,
  never silently merged.
- **Novel biological claims** asserted as fact; the project reports and grades existing public
  evidence, with uncertainty, not new discoveries.
- **Cherry-picked or hype framing**: presenting weak/single-study/preprint evidence as established,
  or omitting contradicting evidence.
- **Promotion of any company's drug or pipeline**; commercially-steered prioritization.
- **Autonomous publication**: no card or patient-facing item ships without the required human
  review/sign-off for its risk tier.

When a request or source falls in the out-of-scope set (e.g., "tell me which drug my child should
take," or a controlled-access dataset), the project refuses that part, explains why in research/
ethics terms, and points to the appropriate resource (the care team; the data's authorized-access
process) rather than proceeding.

---

## Solution approach & architecture

A **data/evidence pipeline**, not an interactive app. The output is an open dataset + a thin static
research-facing view.

**Stack.** TypeScript, ESM, pnpm workspaces (consistent with Hee-Lee Oss engineering conventions). Node
for ingestion/transform CLIs. Source data normalized to JSON/Parquet + a relational store
(SQLite/Postgres) for joins; the published artifact is a versioned, checksummed dataset (JSON/CSV +
a datasheet) plus a static, accessible browsable site (e.g., Astro/Next static export). Anthropic
Claude as the extraction/synthesis reasoning layer behind a thin, provider-neutral LLM client
(model selection and pricing per the Claude API skill; the agent-neutral core carries no
vendor-specific logic, per Hee-Lee Oss rules). Code license **MIT**; content/dataset license
**CC-BY-4.0**; provenance/attribution preserved to every upstream source per its terms.

**Pipeline stages**

1. **Scope & source clearance (`scope/`, `licenses/`).** A curated candidate-target shortlist and
   inclusion/exclusion criteria; a **per-source license register** (name, version, URL, license,
   reuse terms, commercial/derivative status, attribution requirement, in/out decision). Only
   license-cleared, open/aggregate/de-identified sources proceed. This is the binding guardrail and
   the first build item.

2. **Ingestion (`ingest/`).** Version-pinned connectors to cleared sources:
   - **Open Targets Platform** — target–disease association evidence (open data).
   - **DGIdb** (Drug–Gene Interaction Database) — druggability / drug–gene interactions (open).
   - **ChEMBL** — bioactivity / compound–target pharmacology (CC-BY-SA; attribution + share-alike
     tracked).
   - **DepMap / Cancer Dependency Map** — **cell-line, aggregate** CRISPR/RNAi dependency and drug
     sensitivity (open; explicitly *cell-line models, not patient data*).
   - **Broad Drug Repurposing Hub** — annotated approved/clinical drugs for repurposing analysis
     (open).
   - **PMC Open-Access Subset** — open-access Ewing literature for extraction (per-article license;
     only OA-licensed articles ingested, license recorded per article).
   - **ClinicalTrials.gov** — clinical-stage signal / context (public; terms-of-use respected; used
     for *context*, never as enrollment advice).
   - Each connector pins the source **release/version** and records provenance + license at
     ingestion. Restricted sources (COSMIC, OncoKB, NC DrugBank fields) are **not** connected unless
     a license-cleared use is established, and then only quarantined/labeled.

3. **Normalization (`normalize/`).** Map identifiers to stable references (genes → HGNC/Ensembl,
   drugs → ChEMBL/RxNorm where open, terms → an open ontology), so evidence about the same
   target/drug from different sources joins correctly. Checksums on each normalized dataset.

4. **Evidence extraction (`extract/`).** **Human-verified, LLM-assisted** extraction of evidence
   statements from OA literature and structured records into the Evidence model. Each extracted
   assertion carries: the claim, the source (with locator/quote span), retrieval date, source
   version, evidence type, model/extractor version, and a **confidence**; nothing is auto-published.
   A **retraction screen** rejects retracted papers; **preprints are flagged**, not treated as
   peer-reviewed.

5. **Grading (`grade/`).** Apply the **open evidence rubric** to assign each target/assertion an
   evidence tier and an uncertainty level; **conflicting/negative evidence is captured as a
   first-class field**, not discarded. Pre-registered inclusion criteria guard against
   cherry-picking.

6. **Card generation (`cards/`).** Compose per-target **evidence cards**: mechanism, evidence by
   type with grades, conflicting/negative evidence, repurposing notes, open questions, full
   citations, source versions, `lastVerified`/`validUntil`, and a persistent "research use only —
   not medical advice" banner. No card field may contain an unsourced claim (enforced by test).

7. **Review & publish (`review/`, `publish/`).** Domain-expert review + dual sign-off on cards;
   publish the versioned, checksummed, DOI-minted dataset + datasheet + static site.

8. **(Optional) Patient-education layer (`patient/`).** Plain-language summaries sourced **only** to
   NCI / COG / ESMO / CCLG, "informational, not medical advice; consult your care team," gated by a
   blocking oncologist + patient-advocate review. Built on the same provenance machinery but with
   the HIGH-tier gate.

9. **Evaluation (`eval/`).** Expert-audited extraction-accuracy sampling (kill-gate before scaling)
   and a grounded+cited vs blank-slate LLM-judge eval proving the sourced synthesis beats a raw
   model.

**Key decisions**

- **License clearance and provenance are first-class, tested gates**, not documentation — a build
  fails on a missing citation, an NC/controlled-access source in an open output, or a retracted
  citation.
- **Own the grading rubric** (open, published) rather than depend on a non-commercial-restricted
  scheme — both a licensing and a transparency win.
- **Conflicting/negative evidence is a required field**, structurally preventing hype.
- **Human-in-the-loop is mandatory**; the LLM accelerates extraction/synthesis but never publishes
  unverified assertions.
- **Reproducibility by version-pinning** every source release and checksumming datasets; cards
  regenerate deterministically.
- **Two-tier risk model**: research cards (MEDIUM, domain-expert review) ship independently of the
  patient layer (HIGH, oncologist + advocate blocking gate).

---

## Data, licensing & compliance

**THIS SECTION LEADS WITH THE CANCER GUARDRAILS — THEY ARE BINDING.**

**Cancer data guardrails (binding, non-negotiable):**

- **Open-access / aggregate / de-identified data ONLY.** Every source must be open-access,
  aggregate-level, or fully de-identified. **Controlled-access repositories (dbGaP, EGA,
  individual-level biobanks) and ANY identifiable patient data are categorically OUT OF SCOPE** —
  they require authorized access and IRB oversight this donated-lane project does not and will not
  have. No exceptions.
- **Per-source license verification before any use.** No source's content is ingested, extracted,
  or shipped until its license and reuse terms are verified and recorded in the **license
  register**. The register records: source name, version/release, URL, license, commercial-use
  permitted (y/n), derivatives permitted (y/n), share-alike (y/n), attribution requirement, and the
  in/out/quarantine decision with rationale.
- **Non-commercial / restricted sources are gated or excluded.** Resources such as **COSMIC**,
  **OncoKB**, and **academic-only DrugBank** fields carry non-commercial or otherwise restrictive
  licenses; their data is **not** mixed into the CC-BY-4.0 output. They are excluded, or — only if a
  specific use is provably within their license — quarantined, labeled, and kept out of the openly
  redistributed dataset. A license-compatibility test fails the build on any violation.
- **Provenance on EVERY assertion.** No-source-no-claim: every assertion in every card carries a
  citation, retrieval date, source version/accession, and a locator/quote span. A
  provenance-coverage test enforces 100% coverage; an unsourced claim cannot ship.
- **Cell-line ≠ patient.** DepMap/GDSC-style data is **aggregate cell-line model** data and is
  labeled as such; it is never represented as patient or clinical evidence.

**Verified open sources (each pending recorded license verification in the register):**

| Source | Content used | License / terms (to verify + record) | Notes |
|---|---|---|---|
| Open Targets Platform | target–disease associations | open data (verify current terms) | core target evidence |
| DGIdb | drug–gene interactions / druggability | open (verify) | druggability context |
| ChEMBL | compound–target bioactivity | **CC-BY-SA** (attribution + share-alike) | track share-alike obligation |
| DepMap / Cancer Dependency Map | cell-line CRISPR/RNAi dependency, drug sensitivity | open (verify release terms) | **cell-line aggregate, not patient** |
| Broad Drug Repurposing Hub | approved/clinical drug annotations | open (verify) | repurposing analysis |
| PMC Open-Access Subset | OA Ewing literature for extraction | **per-article** (CC-BY / CC-BY-NC / etc.) | ingest only OA-licensed; record per-article license; **NC articles cited, not redistributed** |
| ClinicalTrials.gov | clinical-stage context | public, terms-of-use | **context only; never enrollment advice** |
| Retraction Watch / PubMed retraction notices | retraction screening | verify reuse terms | screen out retracted papers |

**Explicitly excluded / gated:** dbGaP, EGA, individual-level biobanks, any identifiable patient
data (out of scope); COSMIC, OncoKB, academic-only/NC DrugBank fields (NC-restricted — excluded or
quarantined, never in the open output).

**Provenance model.** Each Evidence record links to a `Source` record (name, version/accession,
URL, license, retrieval date, locator/quote, peer-reviewed-vs-preprint flag, retracted flag). Cards
surface citations inline; the no-source-no-claim test rejects any card field lacking a source.

**Staleness is fail-safe, not best-effort.** Each `Source` and each card carries `lastVerified` and
`validUntil` (derived from a per-source review interval — e.g., trials context and fast-moving
literature on a shorter cadence; structured-DB snapshots tied to source release). At publish/serve
time, a card past `validUntil` is **auto-flagged or withheld** until re-verified and re-signed-off;
a staleness test asserts no card serves as current past its window. This makes "the evidence moved
on and the card silently went stale" a visible, gated event.

**Output licensing.** Code: **MIT**. Evidence dataset + cards + datasheet: **CC-BY-4.0** (with all
upstream attributions preserved; ChEMBL's share-alike obligation tracked and honored for any
derived bioactivity content). Docs: CC-BY-4.0. Each release is checksummed and DOI-minted (e.g.,
Zenodo) for citability.

**Privacy / PII stance (conservative).** The project handles **no** patient-level or identifiable
data by construction — only aggregate/open sources. No personal data is collected from users of the
research view. Reviewer identities (experts, oncologist, advocate) are recorded only with consent in
a reviewers ledger and scoped to the versions they approved. **No secrets, tokens, or API keys** in
logs, datasets, or committed files (Hee-Lee Oss rule).

**Attribution.** Every upstream source is attributed per its license in the datasheet and inline;
redistribution preserves attribution and share-alike where required. Patient-facing material (if
shipped) attributes its vetted-body sources (NCI/COG/ESMO/CCLG) explicitly.

---

## Quality, review & risk gates

**THIS SECTION LEADS WITH THE CANCER GUARDRAILS.** No medical advice; provenance on every
assertion; patient-facing content is education only, sourced to vetted bodies, labeled "informational,
not medical advice; consult your care team," and **gated behind a blocking credentialed oncologist +
patient-advocate review before any patient-facing deed ships**.

**Risk tiers (two-tier model):**

- **Research evidence cards & pipeline: MEDIUM.** Needs domain accuracy → review by a credentialed
  domain expert (cancer biologist / computational oncology researcher). This is the core deliverable.
- **Any patient-/family-facing content: HIGH.** Per `docs/good-deed-definition.md`, health content
  requires credentialed expert sign-off before merge. Here that means a **blocking** review by a
  **credentialed pediatric oncologist AND a patient/family advocate** — *both* — before any
  patient-facing item ships. No oncologist + advocate, no patient-facing ship. **This is an explicit
  blocking gate, not advisory.**
- Pure pipeline/infra/tooling tasks are LOW–MEDIUM.

**Required reviews before a deed is "done":**

- **Maintainer review** on all PRs (engineering quality, agent-neutral core, version-pinning, no
  secrets, provenance/retraction/license tests green).
- **License & compliance review** — the license register is updated and the
  license-compatibility + controlled-access-exclusion tests pass before any source's content ships.
- **Provenance gate** — no-source-no-claim test 100% green; retraction screen green; preprints
  flagged.
- **Domain-expert sign-off (MEDIUM)** — a credentialed cancer/computational-biology reviewer signs
  off the evidence cards for biological accuracy, correct grading, and faithful capture of
  conflicting evidence, with **dual sign-off** (two reviewers, or one expert + maintainer) to avoid
  a single point of failure on high-stakes scientific claims. Reviewers disclose conflicts of
  interest (e.g., pharma ties); a conflicted reviewer recuses.
- **Oncologist + patient-advocate BLOCKING review (HIGH)** — *required before any patient-facing
  content ships, with zero exceptions.* The oncologist verifies clinical accuracy and the "not
  medical advice" framing; the patient advocate verifies tone, hope-harm balance, readability, and
  that nothing reads as guidance or false hope. Either can block; both must sign off.

**Every research card is labeled "Research use only — not medical advice."** Every patient-facing
item is labeled "Informational, not medical advice; consult your care team" and sourced only to
vetted bodies.

**Definition of Shipped (project):** a real Ewing/sarcoma research group, cooperative-group science
committee, or research-funding advocacy organization adopts the evidence base and demonstrably uses
it in their work, with provenance verified (100% coverage, 0 retracted, 0 license violations),
domain-expert sign-off recorded, and — for any patient-facing material — the oncologist +
patient-advocate blocking review passed and the "not medical advice" framing upheld.

---

## Roadmap & milestones

Phased: schema + license/provenance guardrails first; ingestion only over cleared sources;
extraction/grading with an accuracy kill-gate; cards (the medium-risk deliverable) with expert
sign-off; repurposing analysis; the optional high-risk patient layer behind its blocking gate;
adoption + sustainability last.

- **M0 — Foundation, schema & guardrails (cold-start).**
  *Goal:* the data model, the binding license/provenance guardrails, the open grading rubric, and a
  green skeleton exist before any source is touched.
  *Exit:* candidate-target shortlist + inclusion/exclusion criteria recorded; evidence/provenance
  data schema merged; **license register + compliance policy** in place (open/aggregate/de-identified
  only; NC/controlled-access excluded); **open evidence-grading rubric** published; monorepo + CI
  green with the **provenance-coverage, license-compatibility, and retraction-screen test harnesses**
  wired in (running on fixtures). "Research use only — not medical advice" framing wired into card
  templates.

- **M1 — Source ingestion & license clearance.**
  *Goal:* version-pinned connectors over cleared open sources, each license-verified at ingestion.
  *Exit:* Open Targets, DGIdb, ChEMBL, DepMap, Drug Repurposing Hub, PMC-OA, and ClinicalTrials.gov
  connectors ingest pinned releases; every source has a verified register entry; identifiers
  normalized; checksums recorded; license-compatibility + controlled-access-exclusion tests green;
  **no NC/controlled-access data present** (verified).

- **M2 — Evidence extraction, verification & grading.**
  *Goal:* human-verified evidence with honest grading.
  *Exit:* human-in-the-loop LLM extraction produces Evidence records with full provenance;
  retraction screen + preprint flagging active; grading rubric applied; **conflicting/negative
  evidence captured**; the **extraction-accuracy kill-gate** (expert-audited sample ≥ 95%) passes —
  otherwise extraction is fixed before scaling. Minimal grounded-vs-blank-slate eval trends ahead.

- **M3 — Target evidence cards (research deliverable, expert-gated).**
  *Goal:* the medium-risk deliverable — fully-sourced, graded cards for the shortlist.
  *Exit:* cards generated for the candidate shortlist with 100% provenance coverage, conflicting
  evidence shown, "research use only" framing; **domain-expert dual sign-off** recorded; published
  as a versioned, checksummed, DOI-minted open dataset + datasheet + research-facing static site.
  *(Card sign-off gated on a secured domain expert.)*

- **M4 — Repurposing candidate analysis (research-only).**
  *Goal:* approved/clinical-stage drugs mapped to Ewing targets, honestly caveated.
  *Exit:* repurposing analysis links cleared-source drug data to graded targets with explicit
  feasibility + safety caveats (pediatric tox/dosing unknowns flagged), zero clinical-use
  implication, full provenance, expert-reviewed; published as a card extension.

- **M5 — (Optional) Patient/family education layer (HIGH, blocking-gated).**
  *Goal:* plain-language education, only if the gate can be met.
  *Exit:* plain-language summaries sourced **only** to NCI/COG/ESMO/CCLG, "informational, not
  medical advice; consult your care team," WCAG 2.2 AA + readability checked, and **signed off by
  BOTH a credentialed pediatric oncologist AND a patient advocate (blocking gate)** before any
  patient-facing item ships. *Gated on both reviewers being secured; if not, M5 does not start and
  the project ships the research layer only.*

- **M6 — Delivery, adoption & sustainability (the deed).**
  *Goal:* a real beneficiary uses the evidence base; the project is maintained.
  *Exit (Definition of Shipped):* a secured research group / cooperative-group committee / advocacy
  funder adopts and uses the evidence base in a recorded way; refresh cadence (`validUntil` +
  source re-pin), maintenance rotation, and outcomes tracking in place. *(Adoption gated on a
  secured beneficiary — TO BE SECURED.)*

Dependencies flow M0 → M1 → M2 → M3 → M4 → M6, with M5 a gated optional branch off M3/M4. The
**domain expert** gates M3 card sign-off; the **oncologist + patient advocate** gate all of M5; a
**secured beneficiary** gates M6 adoption.

---

## Work breakdown

The itemized, schema-mapped backlog lives in **`TASKS.md`**: ~20 tasks across M0–M6 plus a future
backlog, each mapped to the Hee-Lee Oss Task JSON schema, with per-task acceptance criteria for the most
important items, milestone Definitions of Done, and a complete, schema-valid example Task JSON for
the first M0 task (scope + source-license screening — the binding guardrail-leading item). The first
build items are the **scope/license/provenance guardrails and the open grading rubric**, reflecting
that license clearance and provenance are hard product requirements; an **extraction-accuracy
kill-gate** at M2 gates scaling card production; patient-facing tasks (M5) are HIGH-tier and carry
the oncologist + patient-advocate blocking gate.

---

## Governance, roles & stakeholders

- **Maintainer (Owner): TBD.** Owns architecture, the agent-neutral core, CI, version-pinning, the
  provenance/license/retraction test gates, and merge quality.
- **Reviewers / rotation:** at least one engineering reviewer plus a designated **license &
  compliance reviewer** who owns the license register and the controlled-access-exclusion gate.
- **Domain expert reviewer(s) (MEDIUM tier): TO BE SECURED** — a credentialed cancer biologist /
  computational-oncology researcher who signs off evidence cards for accuracy, grading, and honest
  capture of conflicting evidence. **Dual sign-off** preferred on cards (two reviewers, or expert +
  maintainer) to avoid a single point of failure. **Conflict-of-interest disclosure** required;
  a reviewer with a material tie (e.g., to a company whose drug appears in a repurposing card)
  **recuses** from that matter. Sign-off is **version-scoped** and does not carry forward to edits.
- **Credentialed pediatric oncologist (HIGH tier, patient-facing): TO BE SECURED** — verifies
  clinical accuracy and "not medical advice" framing; holds a **blocking veto** on any patient-facing
  content.
- **Patient/family advocate (HIGH tier, patient-facing): TO BE SECURED** — verifies tone,
  hope-harm balance, readability, and that nothing reads as advice or false hope; holds a **blocking
  veto** on any patient-facing content.
- **Steward (last-mile owner): TO BE SECURED** — owns the beneficiary relationship and the
  adoption that constitutes shipping; records outcomes.
- **Partner / beneficiary: TO BE SECURED** — a Ewing/sarcoma research lab/consortium, a
  cooperative-group sarcoma science committee, or a sarcoma research-funding advocacy organization.
- **Community / board:** license edge-cases (e.g., whether any NC source use is ever permissible),
  the patient-layer go/no-go, and the build-vs-mothball/pivot decision go through Hee-Lee Oss governance,
  against the published conflict-of-interest and veto checklist.

**Disagreement fallback.** On scientific accuracy, the domain expert's "do not ship — inaccurate"
cannot be overridden by the maintainer; the content does not ship, the disagreement is logged and
escalated to a second reviewer/governance. On patient-facing content, **either** the oncologist or
the advocate can block, and a block stands until resolved by re-work and re-sign-off — never by
override.

---

## Dependencies & integrations

- **External services:** Anthropic Claude API (extraction/synthesis, behind the neutral LLM client;
  model/pricing per the Claude API skill); a dataset-publishing/DOI service (e.g., Zenodo); static
  hosting for the research view.
- **Datasets / sources (each license-verified + version-pinned):** Open Targets, DGIdb, ChEMBL,
  DepMap/Cancer Dependency Map, Broad Drug Repurposing Hub, PMC Open-Access Subset,
  ClinicalTrials.gov, Retraction Watch / PubMed retraction notices. **Excluded/gated:** dbGaP, EGA,
  individual biobanks, COSMIC, OncoKB, NC DrugBank fields.
- **Vetted bodies (patient layer only):** NCI, Children's Oncology Group (COG), ESMO, CCLG — the
  *only* permitted sources for patient-facing education.
- **Upstream/sibling Hee-Lee Oss projects:** `ewsr1-fli1-knowledge-graph`, `ewing-open-data-catalog`,
  `ewing-literature-corpus`, `ewing-immunotherapy-target-catalog`, `ewing-biomarker-evidence-cards`
  (shared sources, identifiers, and a natural pivot home for the cards).
- **Hee-Lee Oss pieces:** `packages/schema` (Task JSON), `CLAUDE.md` work rules + refusal guardrails,
  `docs/good-deed-definition.md` (risk tiers), `planning/ROADMAP.md` Track 8 cancer guardrails,
  Hee-Lee Oss governance for license/edge-case/patient-layer decisions.
- **Human/decision dependencies (critical path):** a secured **domain expert** (gates M3 card
  sign-off); secured **oncologist + patient advocate** (gate all of M5); a secured **beneficiary +
  steward** (gates M6 adoption).

---

## Risks & mitigations

| Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|
| Content is read/used as medical or treatment advice | Medium | Critical | Persistent "research use only — not medical advice" framing; no recommendations; patient layer gated behind oncologist + advocate blocking review; refuse "what should my child take" queries and redirect to care team | Maintainer / Oncologist |
| Controlled-access or identifiable patient data enters scope | Low | Critical | Hard out-of-scope rule; controlled-access-exclusion test in CI; license register gate; ingestion connectors only target cleared open/aggregate sources | License reviewer |
| Non-commercial / restricted source (COSMIC/OncoKB/NC DrugBank) leaks into the CC-BY output | Medium | High | License register + license-compatibility test fails the build; NC sources excluded or quarantined+labeled, never in the open dataset; own the grading rubric (no OncoKB dependency) | License reviewer |
| Hype: weak/single-study/preprint evidence presented as established, or conflicting evidence omitted | High | High | Mandatory conflicting/negative-evidence field; open grading rubric with uncertainty; preprint flagging; pre-registered inclusion criteria; domain-expert review checks honest grading | Domain expert |
| Citing retracted literature | Medium | High | Retraction screen (Retraction Watch / PubMed notices) at build; 0-retracted target metric; re-screen on each refresh | Maintainer |
| LLM hallucinates or misattributes an extracted assertion | High | High | Human-in-the-loop verification (no auto-publish); no-source-no-claim with locator/quote; expert-audited extraction-accuracy kill-gate (≥ 95%); grounded-vs-blank-slate eval | Maintainer / Domain expert |
| False hope harms families (patient layer) | Medium | Critical | Patient advocate blocking review on tone/hope-harm; oncologist blocking review on accuracy; sources limited to NCI/COG/ESMO/CCLG; "not medical advice; consult your care team" | Advocate / Oncologist |
| No domain expert secured → cards can't be signed off | Medium | High | Dated outreach (expert by 2026-10-31); hold at M2 (extraction/grading on fixtures) without an expert; recruit via sarcoma research networks/cooperative groups | Maintainer |
| No oncologist+advocate secured → patient layer blocked | Medium | High (for M5) | Hard gate: M5 does not start without both; ship research layer only; patient layer is optional, not on the core critical path | Steward |
| No beneficiary secured → can't reach Definition of Shipped | High | High | Honest `TO BE SECURED`/`verifiedNeed:false`; dated partner plan; build-vs-mothball/pivot rule (~2027-03-31: pivot cards into sibling KG/catalog projects or mothball) | Steward / Maintainer |
| Evidence goes stale as the field moves | High | Medium | `lastVerified`/`validUntil` staleness fail-safe (auto-flag/withhold + re-review); version-pinned sources with a refresh cadence | Maintainer |
| Source identifier mismatches corrupt joins (wrong drug/target merged) | Medium | High | Normalize to stable identifiers (HGNC/Ensembl/ChEMBL); mapping tests; expert spot-check of joins | Maintainer |
| Commercial steering (a card favors one company's drug) | Low | High | Target/mechanism-first analysis; commercial neutrality rule; reviewer COI disclosure + recusal; no for-profit primary benefit (Hee-Lee Oss rule) | Domain expert |

---

## Security & privacy

**Threat surface.** This is a data-pipeline + static-publication project with **no patient data and
no user accounts**, so the surface is narrower than an interactive app. Primary concerns:
(1) accidental ingestion of controlled-access/identifiable or NC-licensed data; (2) supply-chain /
dependency compromise in the pipeline; (3) integrity of the published dataset (tampering or silent
corruption); (4) secrets leakage (the Claude API key, any data-service tokens); (5) misuse of the
output as if it were clinical advice.

**Controls.**
- **License/compliance gate as a safety-critical control:** controlled-access-exclusion +
  license-compatibility tests fail the build; the license register is the single source of truth for
  what may be used and redistributed.
- **Provenance & integrity:** no-source-no-claim test; retraction screen; checksums on every
  ingested/normalized/published dataset; version-pinned sources; deterministic regeneration so
  tampering is detectable by re-run + diff; DOI-minted immutable releases.
- **Secrets handling:** the Claude API key and any tokens live only in environment/secret stores,
  never in logs, datasets, receipts, or committed files (Hee-Lee Oss rule); dependency + secret scanning
  in CI.
- **No PII by construction:** only aggregate/open sources; no user accounts on the research view; no
  personal data collected. Reviewer identities stored only with consent, version-scoped.
- **Misuse prevention:** persistent "research use only / not medical advice" framing; the optional
  patient layer is sourced-only-to-vetted-bodies and behind the oncologist + advocate blocking gate;
  the pipeline refuses to emit treatment/dosing/enrollment recommendations.

**Abuse/misuse prevention.** The project will not produce treatment, dosing, or trial-enrollment
advice; will not present unsourced or retracted claims; will not redistribute NC/controlled-access
data; and will not steer toward any commercial product. These are enforced by tests and review
gates, not just stated.

---

## Sustainability & maintenance

After delivery, a named **maintenance rotation** owns the pipeline and the published dataset; the
**steward** owns the beneficiary relationship and outcome tracking. The evidence base carries a
**refresh cadence**: sources are re-pinned to new releases on a schedule, the literature and trials
context are re-screened (including retraction re-screening), and `lastVerified`/`validUntil` drive
the **runtime staleness fail-safe** — a card past its window is auto-flagged or withheld until
re-verified and re-signed-off, so stale evidence cannot silently keep serving as current. Each
refresh is a new checksummed, DOI-minted release with a changelog (what changed, what was added,
what was retracted/downgraded). Outcomes — beneficiary adoption, recorded research-prioritization
impact, provenance/accuracy audit status — are tracked and surfaced, **not** download vanity
metrics. The open pipeline + rubric are themselves reusable public goods for other rare cancers, and
the cards can be contributed into the sibling `ewsr1-fli1-knowledge-graph` / `ewing-open-data-catalog`
projects. The patient layer, if shipped, carries a stricter re-review cadence with renewed
oncologist + advocate sign-off on any material change.

---

## Open questions

- **Candidate-target shortlist scope:** how many targets at launch, and the exact inclusion
  criteria? (Decided in M0; proposal: a curated, evidence-rich shortlist anchored on the
  EWSR1-FLI1/ETS axis and its dependencies, plus well-studied repurposing candidates — depth over
  breadth.)
- **Any permissible NC-source use?** Are COSMIC/OncoKB/NC-DrugBank ever usable in a non-redistributed,
  internal-only step, or excluded entirely? Default: **excluded** from anything that ships; a
  governance decision is needed if any internal use is proposed.
- **Is the patient-facing layer (M5) pursued at all in v1**, or deferred to the dedicated sibling
  `ewing-family-guide` (HIGH) project? Default: defer unless an oncologist + advocate are secured and
  there is clear non-duplicative value.
- **Beneficiary type to prioritize:** research lab vs cooperative-group committee vs advocacy funder?
  (Affects which evidence framing and outputs matter most.)
- **DOI / publishing venue:** Zenodo vs an alternative; how releases and changelogs are versioned.
- **Eval target setting:** the exact extraction-accuracy threshold and audit-sample size (proposal:
  ≥ 95% on a statistically meaningful random sample per release).
- **Lane:** donated by default; is there a future funded lane for expert review hours (with a hard
  budget cap) without compromising reviewer independence?

---

## References

- Proposal: `governance/proposals/ewing-drug-target-evidence.md` *(TO BE CREATED)*
- Hee-Lee Oss work rules & refusal guardrails: `CLAUDE.md`
- Good-deed definition & risk tiers: `docs/good-deed-definition.md`
- Task JSON schema: `packages/schema/src/schemas.ts`
- Portfolio roadmap + Track 8 cancer guardrails: `planning/ROADMAP.md`
- Sibling Hee-Lee Oss plans for house style: `planning/projects/public-official-guide/{PLAN,TASKS}.md`
- Sibling cancer projects (shared sources / pivot home): `ewsr1-fli1-knowledge-graph`,
  `ewing-open-data-catalog`, `ewing-literature-corpus`, `ewing-biomarker-evidence-cards`,
  `ewing-immunotherapy-target-catalog`
- Open data sources: Open Targets Platform, DGIdb, ChEMBL (CC-BY-SA), DepMap/Cancer Dependency Map,
  Broad Drug Repurposing Hub, PMC Open-Access Subset, ClinicalTrials.gov, Retraction Watch
- Vetted patient-information bodies (patient layer only): NCI, Children's Oncology Group (COG),
  ESMO, CCLG

---

## Appendix A — Improvements applied

Twenty-five specific improvements made to this plan over a naive first draft, each **applied** in
the sections above (not merely proposed):

1. **Binding cancer-data guardrail leads the compliance section** — open-access / aggregate /
   de-identified ONLY, with dbGaP/EGA/individual biobanks and any identifiable patient data
   categorically out of scope (stated in *Data, licensing & compliance*, *Scope*, and every task
   header).
2. **Per-source license register as a tested gate**, not prose — a CI license-compatibility +
   controlled-access-exclusion test fails the build on any violation (*Architecture*, task
   `license-001`, `repo-004`).
3. **NC-restricted sources (COSMIC, OncoKB, NC DrugBank) explicitly excluded/gated** from the
   CC-BY output, with the share-alike obligation for ChEMBL (CC-BY-SA) tracked and honored.
4. **Owned, open grading rubric** so the project does not depend on a non-commercial scheme
   (OncoKB) for its evidence tiering — both a licensing and transparency win (*rubric-003*).
5. **No-source-no-claim provenance test (100% coverage)** as a hard CI gate; every assertion
   carries citation + retrieval date + source version + locator/quote.
6. **Mandatory conflicting/negative-evidence capture as a first-class field** — structurally
   prevents hype/cherry-picking (*rubric-003*, *grade-011*, *Success metrics*).
7. **Retracted-literature screen** (Retraction Watch / PubMed notices) with a 0-contamination
   target and re-screening on each refresh.
8. **Preprint vs peer-reviewed flagging** so unreviewed claims are never shown as established.
9. **Human-in-the-loop mandatory** — no LLM-extracted assertion is auto-published (*extract-010*).
10. **Extraction-accuracy kill-gate (expert-audited ≥95%)** before scaling card production, plus a
    grounded-vs-blank-slate eval (*eval-012*) — fail-fast on a bad pipeline.
11. **Cell-line ≠ patient labeling** — DepMap dependency data is explicitly aggregate cell-line
    model data, never represented as patient/clinical evidence (*ingest-007*).
12. **Version-pinning + checksums on every dataset** for reproducibility; cards regenerate
    deterministically (*normalize-009*, *Security & privacy*).
13. **DOI-minted, citable, immutable releases** with changelogs (what changed/added/retracted) so
    the evidence base is properly citable by researchers (*publish-015*).
14. **Staleness fail-safe** (`lastVerified`/`validUntil`) — cards past their window are auto-flagged
    or withheld until re-verified and re-signed-off, at serve time (*Data*, *Sustainability*).
15. **Two-tier risk model** — research cards (MEDIUM, domain-expert review) ship independently of
    the patient layer (HIGH); the project is not blocked on the hardest gate.
16. **Oncologist + patient-advocate review made an explicit BLOCKING gate** for any patient-facing
    content, with either able to veto — not advisory (*Quality gates*, *M5*).
17. **Patient sources restricted to vetted bodies (NCI/COG/ESMO/CCLG)** with the mandatory
    "informational, not medical advice; consult your care team" label.
18. **Dual sign-off on cards** (two reviewers, or expert + maintainer) to remove a single point of
    failure on high-stakes scientific claims (*review-014*).
19. **Reviewer conflict-of-interest disclosure + recusal** (e.g., pharma ties), with version-scoped
    sign-off that does not carry forward to edits (*Governance*).
20. **Pre-registered evidence inclusion criteria** to guard against post-hoc cherry-picking
    (*rubric-003*, *grade-011*).
21. **Repurposing analysis carries explicit pediatric tox/dosing caveats and zero clinical-use
    implication**, plus commercial neutrality (no single-company steering) (*M4*, *repurpose-016*).
22. **Hope-harm framing as an advocate review criterion** — false-hope language is a blocking review
    failure for patient content (*Quality gates*, *Risks*).
23. **Dated partner-acquisition plan + build-vs-mothball/pivot decision rule** (pivot cards into
    sibling KG/catalog projects, or mothball, rather than ship to no beneficiary) — honest about the
    unsecured partner (*Executive summary*, *Risks*, *deliver-019*).
24. **Accessibility (WCAG 2.2 AA) + plain-language readability** required for any patient-facing
    layer (*M5*, *patient-018*).
25. **Outcome-based success metrics (beneficiary adoption + research-prioritization impact)**, not
    download/vanity counts; honest `verifiedNeed:false` until a real beneficiary is secured
    (*Success metrics*, *Sustainability*).

---

## Review sign-off

**Reviewer:** Plan author (senior staff engineer + TPM), self-review pass for completeness and
correctness against the PLAN_SPEC 17-section structure, the Ofelia depth bar, the Hee-Lee Oss rules
(`CLAUDE.md`), the good-deed definition + risk tiers, the Track-8 cancer guardrails, and the Task
JSON schema. **Date:** 2026-06-28.

**Completeness check.** All 17 required H2 sections present and in order (Executive summary →
References). `Data, licensing & compliance` and `Quality, review & risk gates` both **lead with the
binding cancer guardrails**, as required. The oncologist + patient-advocate review is an **explicit
blocking gate** before any patient-facing deed ships (HIGH tier), called out in the executive
summary, quality gates, governance, risks, and milestone M5. TASKS.md provides 21 schema-mapped
tasks across M0–M6 plus a 6-item future backlog, with milestone tables, per-task acceptance
criteria for the key items, milestone Definitions of Done, and a complete example Task JSON.

**Correctness checks performed and fixed.**
- *Schema validity of the example Task JSON:* verified all 16 `required` fields are present
  (`id, title, project, type, lane, priority, domain, riskTier, urgent, deliverable, tokenEstimate,
  status, context, objective, acceptanceCriteria, output, verifiedNeed`); all enum values legal
  (`type:research`, `lane:donated`, `priority:high`, `riskTier:medium`, `deliverable:document`,
  `tokenEstimate:small`, `status:open`); `acceptanceCriteria` has ≥1 item; `output` non-empty;
  no `additionalProperties`; donated lane so no `fundedBudgetUsd` required. **Valid.**
- *Honesty:* `verifiedNeed:false` and `requestor:"TO BE SECURED"` on the example and throughout;
  no invented partner, expert, oncologist, or advocate.
- *Risk tiering:* research cards/pipeline = MEDIUM (domain accuracy); **all patient-facing tasks =
  HIGH** with the oncologist + advocate blocking gate (`patient-017`, `patient-018`, `i18n-024`).
  Verified consistency between PLAN risk tiers and TASKS riskTier columns.
- *License rigor:* COSMIC/OncoKB/NC-DrugBank excluded; ChEMBL CC-BY-SA share-alike tracked; PMC-OA
  per-article licensing recorded; controlled-access categorically excluded — consistent across
  *Scope*, *Data*, *Risks*, and tasks.
- *No-medical-advice framing:* "research use only" on research cards; "informational, not medical
  advice; consult your care team" on patient content — present in templates (`repo-004`), cards
  (`cards-013`), and patient tasks.
- *Task ID/dependency consistency:* IDs are unique and stable (`ewing-drug-target-evidence-<area>-NNN`);
  dependency references (e.g., `eval-012` depends on `extract-010`; `cards-013` on `grade-011`+`eval-012`)
  resolve to real tasks; reviewer roles match the Governance section.
- *Hee-Lee Oss engineering conventions:* TypeScript/ESM/pnpm; MIT code / CC-BY-4.0 content; agent-neutral
  core with Anthropic specifics behind a provider-neutral LLM client; no secrets in logs/artifacts.

**Outstanding items for a human decision** (also in *Open questions*): whether to pursue the
patient-facing layer (M5) in v1 vs defer to the sibling `ewing-family-guide`; whether any
NC-restricted source use is ever permissible (default: excluded); the candidate-target shortlist
size; the publishing/DOI venue; and the exact extraction-accuracy threshold/sample size. None of
these block M0–M2; all are scheduled or gated.

**Verdict:** Plan and backlog are internally consistent, schema-valid, guardrail-compliant, and at
the required depth. Approved as Draft v0.1.0 for Hee-Lee Oss governance review.
