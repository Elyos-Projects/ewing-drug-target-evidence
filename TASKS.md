# Ewing-Drug-Target-Evidence — TASKS.md

> Status: Draft · Version: 0.1.0 · Last updated: 2026-06-28 · Owner: TBD (maintainer) · Lane: donated

Backlog for **Ewing-Drug-Target-Evidence** (slug: `ewing-drug-target-evidence`), an open,
**research-only** evidence base on candidate drug targets and drug-repurposing hypotheses for Ewing
Sarcoma, built from open-access / aggregate / de-identified sources only. See `PLAN.md` for full
context.

**Binding cancer guardrails (apply to every task):** open-access / aggregate / de-identified data
**only** — controlled-access (dbGaP, EGA, individual biobanks) and any identifiable patient data are
out of scope; **verify and record each source's license** before use (NC sources excluded/gated);
**provenance on every assertion** (no-source-no-claim); **no medical advice** — research cards are
labeled "research use only," and any patient-facing content is education only, sourced to
NCI/COG/ESMO/CCLG, labeled "informational, not medical advice; consult your care team," and **gated
behind a BLOCKING credentialed oncologist + patient-advocate review (riskTier high)**.

No beneficiary, domain expert, oncologist, or patient advocate is yet secured, so delivery-dependent
tasks carry `requestor: TO BE SECURED` and `verifiedNeed: false`.

## How these tasks map to Hee-Lee Oss

Each task below becomes a Hee-Lee Oss **Task JSON** validated against `packages/schema/src/schemas.ts`.
Field mapping:

- **id** — stable slug `ewing-drug-target-evidence-<area>-NNN`.
- **title** — the task title in the milestone table.
- **project** — `ewing-drug-target-evidence`.
- **type** — one of `code | research | writing | data | design-spec | maintenance`.
- **lane** — `donated` (default; no funded tasks planned. Any `funded` task must add
  `fundedBudgetUsd` with a hard cap).
- **priority** — `high | medium | low`.
- **domain** — array, e.g. `["cancer","ewing-sarcoma","drug-targets","bioinformatics","research"]`.
- **riskTier** — `low | medium | high`. Research evidence/pipeline = `medium` (domain accuracy);
  **any patient-facing content = `high`** (oncologist + advocate blocking gate); pure infra = `low`.
- **urgent** — boolean (no urgent tasks at cold-start).
- **deliverable** — `pr | dataset | document | translation`.
- **tokenEstimate** — `small | medium | large` (maps to the Size column).
- **status** — `open | in-progress | review | delivered | done` (all start `open`).
- **context / objective / acceptanceCriteria[] / resources[] / output** — per task.
- **requestor** — beneficiary/steward/expert; `TO BE SECURED` where unknown.
- **verifiedNeed** — `true` only once a specific partner/need is confirmed; otherwise `false`
  (currently `false` everywhere — no beneficiary secured).
- **outputLicense** — code: `MIT`; content/dataset/cards/docs: `CC-BY-4.0`.

Size legend: small ≈ tokenEstimate `small`, med ≈ `medium`, large ≈ `large`.
Reviewer "Domain expert" = credentialed cancer biologist / computational-oncology researcher
(MEDIUM-tier sign-off, **TO BE SECURED**). Reviewer "Oncologist + Advocate" = credentialed pediatric
oncologist **and** patient/family advocate (HIGH-tier **blocking** sign-off, **TO BE SECURED**).
"License reviewer" = license & compliance reviewer.

---

## Milestone M0 — Foundation, schema & guardrails (cold-start)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| ewing-drug-target-evidence-scope-000 | Scope, candidate-target shortlist + in-scope source list (license-screened) with inclusion/exclusion criteria | research | small | medium | document | — | Maintainer + License reviewer |
| ewing-drug-target-evidence-license-001 | Per-source license register + compliance policy (open/aggregate/de-identified only; NC + controlled-access excluded) | design-spec | medium | medium | document | — | License reviewer + Maintainer |
| ewing-drug-target-evidence-schema-002 | Evidence/Target/Drug/Source/Card data schema + provenance model (no-source-no-claim) | design-spec | medium | medium | document | — | Maintainer + Domain expert |
| ewing-drug-target-evidence-rubric-003 | Open evidence-grading rubric + mandatory conflicting/negative-evidence + uncertainty spec | design-spec | medium | medium | document | 002 | Domain expert |
| ewing-drug-target-evidence-repo-004 | Monorepo + pnpm + TS/ESM + CI + provenance/license/retraction test harnesses (on fixtures) | code | small | low | pr | 001, 002 | Maintainer |

**Acceptance criteria — key tasks**

- **ewing-drug-target-evidence-scope-000** (scope + source screening)
  - Defines the candidate-target shortlist and explicit inclusion/exclusion criteria (depth over
    breadth; anchored on the EWSR1-FLI1/ETS axis + its dependencies + well-studied repurposing
    candidates).
  - Lists in-scope sources and screens each as open-access / aggregate / de-identified; **explicitly
    excludes** controlled-access (dbGaP, EGA, individual biobanks), identifiable patient data, and
    NC-restricted sources (COSMIC, OncoKB, NC DrugBank) from anything that ships.
  - Records the "research use only — not medical advice" framing as a project-wide requirement.

- **ewing-drug-target-evidence-license-001** (license register + policy)
  - A register entry per source: name, version/release, URL, license, commercial-use (y/n),
    derivatives (y/n), share-alike (y/n), attribution requirement, in/out/quarantine decision +
    rationale.
  - Encodes the binding policy: open/aggregate/de-identified only; NC + controlled-access excluded
    from shipped output; ChEMBL share-alike obligation tracked; per-article PMC-OA licensing recorded.
  - Becomes the single source of truth the license-compatibility + controlled-access-exclusion CI
    tests check against.

- **ewing-drug-target-evidence-rubric-003** (grading rubric)
  - Publishes an **open** evidence-tiering rubric (genetic dependency / expression-biomarker /
    in-vitro / in-vivo-PDX / clinical-stage) with an explicit uncertainty level per assertion — and
    does **not** depend on any NC-restricted scheme (e.g., OncoKB).
  - Makes **conflicting/negative evidence a required, first-class field**, and defines
    pre-registered inclusion criteria to prevent cherry-picking.
  - Defines preprint-vs-peer-reviewed and retracted flags.

- **ewing-drug-target-evidence-repo-004** (skeleton + test gates)
  - pnpm/TS/ESM monorepo; `pnpm build && pnpm test && pnpm lint` green in CI.
  - Wires the **no-source-no-claim (provenance-coverage)**, **license-compatibility /
    controlled-access-exclusion**, and **retraction-screen** test harnesses, running on fixtures.
  - Card template carries the persistent "research use only — not medical advice" banner.

**M0 Definition of Done:** scope + shortlist + inclusion/exclusion recorded; license register +
compliance policy in place; evidence/provenance schema + open grading rubric (with mandatory
conflicting-evidence + uncertainty) merged; skeleton + CI green with provenance/license/retraction
test harnesses wired in on fixtures; "research use only" framing wired into card templates.

---

## Milestone M1 — Source ingestion & license clearance

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| ewing-drug-target-evidence-ingest-005 | Open Targets + DGIdb connectors (target–disease + drug–gene), version-pinned + license-verified | code | medium | medium | pr | 001, 004 | License reviewer + Maintainer |
| ewing-drug-target-evidence-ingest-006 | ChEMBL (CC-BY-SA, share-alike tracked) + Broad Drug Repurposing Hub connectors | code | medium | medium | pr | 001, 004 | License reviewer + Maintainer |
| ewing-drug-target-evidence-ingest-007 | DepMap dependency connector (cell-line aggregate CRISPR/RNAi; "not patient data" labeled) | code | medium | medium | pr | 001, 004 | Maintainer |
| ewing-drug-target-evidence-ingest-008 | PMC-OA literature corpus + ClinicalTrials.gov context + retraction/preprint flagging | data | medium | medium | dataset | 001, 004 | License reviewer + Maintainer |
| ewing-drug-target-evidence-normalize-009 | Identifier normalization (genes→HGNC/Ensembl, drugs→ChEMBL/RxNorm) + checksums + join tests | code | medium | medium | pr | 005, 006, 007, 008 | Maintainer |

**Acceptance criteria — key tasks**

- **ewing-drug-target-evidence-ingest-007** (DepMap connector)
  - Ingests **aggregate cell-line model** dependency/sensitivity data at a **pinned release**;
    records provenance + license in the register.
  - Every record is labeled as cell-line model data and **never** represented as patient/clinical
    evidence.

- **ewing-drug-target-evidence-ingest-008** (literature + trials + retraction screen)
  - Ingests only **OA-licensed** PMC articles; records per-article license; NC articles may be
    **cited** but their text is **not redistributed**.
  - ClinicalTrials.gov used for **context only** — never enrollment advice.
  - **Retraction screen** flags/rejects retracted papers; preprints flagged as not peer-reviewed.

- **ewing-drug-target-evidence-normalize-009** (normalization + integrity)
  - Maps identifiers across sources to stable references so the same target/drug joins correctly;
    join/mapping tests pass; checksums recorded on every normalized dataset.

**M1 Definition of Done:** all in-scope connectors ingest **version-pinned** releases with a verified
license-register entry each; identifiers normalized with passing join tests; checksums recorded;
license-compatibility + controlled-access-exclusion tests green; **no NC/controlled-access data
present** (verified).

---

## Milestone M2 — Evidence extraction, verification & grading

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| ewing-drug-target-evidence-extract-010 | Human-verified LLM-assisted evidence extraction (full provenance; no auto-publish) | code | large | medium | pr | 008, 009 | Maintainer + Domain expert |
| ewing-drug-target-evidence-grade-011 | Apply grading rubric + capture conflicting/negative evidence + uncertainty per target | code | medium | medium | pr | 003, 010 | Domain expert |
| ewing-drug-target-evidence-eval-012 | Extraction-accuracy kill-gate (expert-audited sample ≥95%) + grounded-vs-blank-slate eval | code | small | medium | pr | 010 | Domain expert + Maintainer |

**Acceptance criteria — key tasks**

- **ewing-drug-target-evidence-extract-010** (extraction)
  - Each extracted assertion carries claim + source + locator/quote + retrieval date + source
    version + evidence type + extractor/model version + confidence.
  - **No assertion is auto-published**; a human verifies before it enters the evidence base;
    no-source-no-claim test passes.
  - Retracted sources excluded; preprints flagged.

- **ewing-drug-target-evidence-grade-011** (grading + honesty)
  - Each target/assertion graded per the open rubric with an explicit uncertainty level.
  - **Conflicting/negative evidence captured as a required field** wherever it exists; pre-registered
    inclusion criteria applied (no cherry-picking).
  - Domain-expert review confirms grading is honest and faithful.

- **ewing-drug-target-evidence-eval-012** (kill-gate)
  - Expert audits a random sample of extracted assertions against their cited sources; **≥ 95%**
    must match or extraction is fixed and re-audited **before scaling** card production.
  - A grounded+cited vs blank-slate LLM-judge eval shows grounded+cited trends clearly ahead.

**M2 Definition of Done:** human-verified evidence with full provenance; retraction screen + preprint
flagging active; rubric applied with conflicting/negative evidence captured; the **extraction-accuracy
kill-gate (≥95%)** passes and the grounded-vs-blank-slate eval trends ahead — otherwise extraction is
fixed before M3 scaling.

---

## Milestone M3 — Target evidence cards (research deliverable, expert-gated)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| ewing-drug-target-evidence-cards-013 | Generate target evidence cards for the shortlist (sourced, graded, conflicting evidence, "research use only") | writing | large | medium | document | 011, 012 | Domain expert |
| ewing-drug-target-evidence-review-014 | Domain-expert dual sign-off of cards (accuracy, grading, honest conflicting-evidence; COI recusal) | research | medium | medium | document | 013 | Domain expert (x2) + Maintainer |
| ewing-drug-target-evidence-publish-015 | Publish versioned, checksummed, DOI-minted open dataset + datasheet + research-facing static site | code | medium | medium | dataset | 014 | Maintainer |

**Acceptance criteria — key tasks**

- **ewing-drug-target-evidence-cards-013** (cards)
  - One card per shortlisted target: mechanism, evidence by type with grades + uncertainty,
    **conflicting/negative evidence shown**, repurposing notes, open questions, full citations with
    source versions, `lastVerified`/`validUntil`, and a persistent "research use only — not medical
    advice" banner.
  - **100% provenance coverage** (no-source-no-claim test passes); 0 retracted citations; 0
    NC/controlled-access data.

- **ewing-drug-target-evidence-review-014** (expert dual sign-off)
  - A credentialed domain expert reviews each card for biological accuracy, correct grading, and
    faithful conflicting-evidence capture; **dual sign-off** recorded (two reviewers, or expert +
    maintainer).
  - Reviewer COI disclosed; a conflicted reviewer recuses; sign-off is version-scoped.

- **ewing-drug-target-evidence-publish-015** (publish)
  - Dataset + cards + **datasheet** (with attribution + license per source, share-alike honored)
    published under CC-BY-4.0; checksummed; **DOI-minted** (citable, immutable release).
  - Research-facing static site renders cards accessibly with citations and the "research use only"
    framing.

**M3 Definition of Done:** fully-sourced, graded cards for the shortlist with 100% provenance,
conflicting evidence shown, and "research use only" framing; **domain-expert dual sign-off**
recorded; published as a versioned, checksummed, DOI-minted open dataset + datasheet + static site.
*(Card sign-off gated on a secured domain expert.)*

---

## Milestone M4 — Repurposing candidate analysis (research-only)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| ewing-drug-target-evidence-repurpose-016 | Map approved/clinical-stage drugs to Ewing targets with feasibility + safety caveats (research-only) | research | medium | medium | document | 013, 015 | Domain expert |

**Acceptance criteria — ewing-drug-target-evidence-repurpose-016**
- Links cleared-source drug data (Drug Repurposing Hub, ChEMBL, DGIdb) to graded targets; every
  link fully sourced.
- Explicit feasibility + safety caveats (e.g., **pediatric tox/dosing unknowns flagged**); **zero
  implication of clinical use**; commercially neutral (no single-company steering).
- "Research use only — not medical advice" framing; domain-expert reviewed.

**M4 Definition of Done:** a sourced, honestly-caveated, research-only repurposing analysis published
as a card extension; reviewed by a domain expert; no clinical-use implication; commercial neutrality
upheld.

---

## Milestone M5 — (Optional) Patient/family education layer (HIGH, blocking-gated)

> **Gate:** M5 does **not start** unless **both** a credentialed pediatric oncologist **and** a
> patient/family advocate are secured. Sources limited to **NCI / COG / ESMO / CCLG**. Every item is
> "informational, not medical advice; consult your care team" and requires **both** reviewers'
> **blocking** sign-off before any patient-facing deed ships.

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| ewing-drug-target-evidence-patient-017 | Secure pediatric oncologist + patient advocate + advocacy partner (blocking-gate prerequisite) | research | medium | high | document | 015 | Steward + Oncologist + Advocate |
| ewing-drug-target-evidence-patient-018 | Plain-language Ewing research/target education (NCI/COG/ESMO/CCLG only; "not medical advice"; WCAG 2.2 AA) | writing | medium | high | document | 017 | Oncologist + Advocate (blocking) |

**Acceptance criteria — key tasks**

- **ewing-drug-target-evidence-patient-017** (secure the gate)
  - A credentialed pediatric oncologist **and** a patient/family advocate are secured and recorded
    (with consent, COI disclosed); `verifiedNeed` for patient tasks flips to `true` only when both
    are in place. If not secured, **M5 does not start** and the project ships the research layer only.

- **ewing-drug-target-evidence-patient-018** (patient education)
  - Plain-language; sourced **only** to NCI/COG/ESMO/CCLG (no primary-literature claims surfaced as
    patient guidance); every claim attributed.
  - Persistent "informational, not medical advice; consult your care team" label; **no** treatment/
    dosing/enrollment recommendation; honest hope-harm framing (no false hope).
  - Meets WCAG 2.2 AA + a plain-language readability target.
  - **BLOCKING sign-off by BOTH the oncologist AND the advocate** recorded before any item ships;
    either can block; a block stands until re-worked and re-signed-off.

**M5 Definition of Done:** *(only if pursued and gated)* plain-language education sourced only to
vetted bodies, accessible, "not medical advice," with **both** the oncologist and advocate blocking
sign-offs recorded. If the gate cannot be met, M5 is not shipped and the research layer ships alone.

---

## Milestone M6 — Delivery, adoption & sustainability (the deed)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| ewing-drug-target-evidence-deliver-019 | Secure beneficiary/steward + recorded adoption of the evidence base (the deed) | research | medium | medium | document | 015, 016 | Steward + Domain expert |
| ewing-drug-target-evidence-sustain-020 | Refresh cadence (validUntil + source re-pin + retraction re-screen) + maintenance rotation + outcomes tracking | maintenance | medium | medium | document | 019 | Maintainer + Steward |

**Acceptance criteria — key tasks**

- **ewing-drug-target-evidence-deliver-019** (the deed)
  - A real Ewing/sarcoma research group, cooperative-group science committee, or research-funding
    advocacy org is secured; steward assigned; `verifiedNeed` flips to `true`.
  - The beneficiary demonstrably uses the evidence base in a recorded way (target prioritization,
    review scoping, or funding input), beneficiary-attested.
  - If no beneficiary by **~2027-03-31**, apply the **build-vs-mothball/pivot rule** (PLAN exec
    summary): pivot the cards into a sibling project (`ewsr1-fli1-knowledge-graph` /
    `ewing-open-data-catalog`) or mothball to maintenance-only — recorded in governance — rather than
    ship to no one.

- **ewing-drug-target-evidence-sustain-020** (sustain)
  - Refresh cadence defined: source re-pin + literature/trials re-screen (incl. retraction
    re-screen); `lastVerified`/`validUntil` staleness fail-safe in force (stale cards auto-flagged/
    withheld until re-signed-off); each refresh a new checksummed, DOI-minted release with a
    changelog.
  - Named maintenance rotation; outcomes dashboard tracks adoption + research-prioritization impact +
    audit status (not download counts).

**M6 Definition of Done:** project-level **Definition of Shipped** met — a real beneficiary adopts
and uses the evidence base in a recorded way, provenance verified, domain-expert sign-off recorded
(and patient-layer oncologist+advocate sign-off if that layer shipped); refresh cadence + maintenance
rotation + outcomes tracking in place. *(Adoption gated on a secured beneficiary — TO BE SECURED.)*

---

## Backlog / future

| ID | Title | Type | Size | Risk | Deliverable | Notes |
|---|---|---|---|---|---|---|
| ewing-drug-target-evidence-biomarker-021 | Link target evidence to biomarker context (feeds `ewing-biomarker-evidence-cards`) | data | medium | medium | dataset | Cross-project; same provenance bar |
| ewing-drug-target-evidence-immuno-022 | Surface/antigen immunotherapy target overlap (feeds `ewing-immunotherapy-target-catalog`) | research | medium | medium | document | Cross-project; literature + cleared sources |
| ewing-drug-target-evidence-api-023 | Read-only query API + machine-readable export of the evidence base | code | medium | low | pr | After M3; reuse-friendly |
| ewing-drug-target-evidence-i18n-024 | Translate patient-education layer (per-language expert + advocate review) | writing | medium | high | translation | Only if M5 shipped; HIGH-tier per language |
| ewing-drug-target-evidence-rarecancer-025 | Generalize pipeline + rubric as a reusable rare-cancer template | code | large | medium | pr | Public-good reuse beyond Ewing |
| ewing-drug-target-evidence-trials-026 | Deeper ClinicalTrials.gov context linkage (context-only; hand off finding to `ewing-trial-finder`) | data | medium | medium | dataset | Never enrollment advice |

---

## Generated task index

Every milestone/backlog row above is now realized as a schema-valid, executable `tasks/<id>.json`
(validated against `packages/schema/src/schemas.ts`; `filename == id`; all `status: open`). The JSON
files carry the per-task `acceptanceCriteria` (reused verbatim from the "Acceptance criteria — key
tasks" blocks where present, otherwise derived from each milestone's row title + Definition of Done),
`context` (with the binding cancer guardrails), `objective`, and `output`. `TASKS.md` remains the
human-readable backlog authority; `tasks/*.json` is what the Hee-Lee Oss CLI executes.

**Fan-out notes (honest, bounded — no fabricated items):**

- **`...-cards-013`** is kept as a single card-generation task over "the shortlist." The candidate-target
  shortlist is *defined by* `...-scope-000` and is not enumerated in this backlog, so per-target card
  JSONs are intentionally **not** fabricated here; cards expand against the shortlist once `scope-000`
  fixes it.
- **`...-i18n-024`** is one representative per-language translation task (`type: writing`,
  `deliverable: translation`, `riskTier: high`). Concrete target languages are **not** enumerated in
  the plan and are **not** fabricated; they expand per language on partner/scope confirmation, each
  with its own credentialed-reviewer + advocate blocking sign-off, and **only if M5 shipped**.
- **`...-patient-017` / `...-patient-018`** (M5) and **`...-i18n-024`** are HIGH-tier and **blocking-gated**
  on a secured pediatric oncologist + patient/family advocate; they ship nothing until both sign off.
  No task authored here produces medical advice, eligibility/enrollment determinations, dosing, trial
  ranking, or prognosis — those remain refused per the binding guardrails.

Generated ids (27 total; `scope-000` was the pre-existing seed, 26 added):

```
ewing-drug-target-evidence-scope-000        ewing-drug-target-evidence-cards-013
ewing-drug-target-evidence-license-001      ewing-drug-target-evidence-review-014
ewing-drug-target-evidence-schema-002       ewing-drug-target-evidence-publish-015
ewing-drug-target-evidence-rubric-003       ewing-drug-target-evidence-repurpose-016
ewing-drug-target-evidence-repo-004         ewing-drug-target-evidence-patient-017
ewing-drug-target-evidence-ingest-005       ewing-drug-target-evidence-patient-018
ewing-drug-target-evidence-ingest-006       ewing-drug-target-evidence-deliver-019
ewing-drug-target-evidence-ingest-007       ewing-drug-target-evidence-sustain-020
ewing-drug-target-evidence-ingest-008       ewing-drug-target-evidence-biomarker-021
ewing-drug-target-evidence-normalize-009    ewing-drug-target-evidence-immuno-022
ewing-drug-target-evidence-extract-010      ewing-drug-target-evidence-api-023
ewing-drug-target-evidence-grade-011        ewing-drug-target-evidence-i18n-024
ewing-drug-target-evidence-eval-012         ewing-drug-target-evidence-rarecancer-025
                                            ewing-drug-target-evidence-trials-026
```

---

## Example task JSON

Complete, schema-valid Task JSON for the first M0 task (`ewing-drug-target-evidence-scope-000`):

```json
{
  "id": "ewing-drug-target-evidence-scope-000",
  "title": "Scope, candidate-target shortlist + in-scope source list (license-screened) with inclusion/exclusion criteria",
  "project": "ewing-drug-target-evidence",
  "type": "research",
  "lane": "donated",
  "priority": "high",
  "domain": ["cancer", "ewing-sarcoma", "drug-targets", "bioinformatics", "research"],
  "riskTier": "medium",
  "urgent": false,
  "deliverable": "document",
  "tokenEstimate": "small",
  "status": "open",
  "context": "Ewing-Drug-Target-Evidence is an open, RESEARCH-ONLY evidence base on candidate drug targets and drug-repurposing hypotheses for Ewing Sarcoma, a rare cancer of children, adolescents, and young adults. It is not medical advice and not a treatment tool. Binding cancer guardrails: open-access / aggregate / de-identified data ONLY (controlled-access dbGaP/EGA/individual biobanks and any identifiable patient data are out of scope); every source's license verified before use (non-commercial-restricted sources like COSMIC/OncoKB/NC-DrugBank excluded or gated, never in the shipped output); provenance on every assertion. This is the cold-start task that fixes scope and screens sources before any ingestion. No beneficiary, domain expert, oncologist, or patient advocate is yet secured.",
  "objective": "Define the project's candidate-target shortlist and explicit inclusion/exclusion criteria, and screen every prospective data source for license + open/aggregate/de-identified eligibility, producing the scoping document that gates all downstream ingestion, extraction, and card work.",
  "acceptanceCriteria": [
    "Defines the candidate-target shortlist and explicit inclusion/exclusion criteria (depth over breadth; anchored on the EWSR1-FLI1/ETS axis, its genetic dependencies, and well-studied repurposing candidates)",
    "Screens each prospective source as open-access / aggregate / de-identified and records the in/out decision (in-scope: Open Targets, DGIdb, ChEMBL, DepMap [cell-line aggregate], Broad Drug Repurposing Hub, PMC Open-Access Subset, ClinicalTrials.gov [context only])",
    "Explicitly excludes controlled-access repositories (dbGaP, EGA, individual-level biobanks), any identifiable patient data, and non-commercial-restricted sources (COSMIC, OncoKB, academic-only DrugBank fields) from anything that ships",
    "Records the project-wide 'research use only - not medical advice' framing and notes that any patient-facing layer is HIGH-tier and gated behind a blocking oncologist + patient-advocate review",
    "Establishes that each in-scope source still requires a verified license-register entry (license-001) and version-pinning before its content is used",
    "Reviewed by the maintainer and the license & compliance reviewer (decision + rationale recorded)"
  ],
  "resources": [
    "planning/projects/ewing-drug-target-evidence/PLAN.md",
    "CLAUDE.md",
    "docs/good-deed-definition.md",
    "packages/schema/src/schemas.ts",
    "planning/ROADMAP.md"
  ],
  "output": "A reviewed scoping document defining the candidate-target shortlist, inclusion/exclusion criteria, and the license-screened in-scope source list (with explicit exclusions) - the contract that the license register (license-001), data schema (schema-002), and all ingestion tasks (M1) build against.",
  "requestor": "TO BE SECURED",
  "verifiedNeed": false,
  "outputLicense": "CC-BY-4.0"
}
```
