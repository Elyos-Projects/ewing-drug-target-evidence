# Competitive + Improvement Analysis — `ewing-drug-target-evidence`

> Analyst review of `PLAN.md` (Draft v0.1.0, 2026-06-28) and `TASKS.md`. Scope: an open,
> **research-only**, provenance-first evidence base on candidate drug targets and repurposing
> hypotheses for Ewing Sarcoma, synthesized from open sources (Open Targets, ChEMBL, DepMap,
> DGIdb, PMC-OA, ClinicalTrials.gov). Medium risk on the research surface; high risk on any
> patient-facing surface. Competitor claims below are grounded in cited public sources.

---

## 1. Correctness & completeness review of PLAN.md

The plan is unusually disciplined: the guardrails (open-data-only, per-source license register,
no-source-no-claim, conflicting-evidence-as-first-class-field, retraction screen, two-tier risk
model, staleness fail-safe, honest `verifiedNeed:false`) are exactly right for this domain and are
already wired into tasks and CI gates. The criticism below is therefore about gaps and unsated
rigor, not direction.

**1.1 Evidence-grading methodology is named but not specified — the single biggest gap.**
The plan repeatedly commits to "an open, published evidence rubric" and *not* depending on a
non-commercial scheme (OncoKB). Good. But the rubric is the scientific heart of the product and
PLAN/TASKS describe only its *shape* (tiers: genetic-dependency / expression / in-vitro / in-vivo-PDX
/ clinical-stage; plus an uncertainty level). It does not say **how tiers combine**, how a target
with strong preclinical + failed-clinical evidence is scored, or what the uncertainty scale *is*
(ordinal? GRADE-style? confidence interval?). Without a pre-committed, inter-rater-tested rubric,
the "≥95% extraction accuracy" gate measures faithful *transcription* of claims but **not faithful
grading** — two experts could grade the same evidence two tiers apart and both pass the audit.
Recommend: adopt/adapt an existing transparent framework rather than inventing one (e.g., the
Open Targets association-score model is open and documented — see §2 — and ESMO Scale for Clinical
Actionability of molecular Targets (ESCAT) and the AMP/ASCO/CAP tiers are public conceptual
anchors), and **measure inter-rater reliability (Cohen's/Fleiss' kappa) on grading**, not just
extraction match. As written, grading reliability is unmeasured.

**1.2 Preclinical-vs-clinical conflation is acknowledged but not operationalized.**
The plan lists "clinical-stage signal" as one evidence tier and flags "pediatric tox/dosing
unknowns," but the dominant failure mode in Ewing target literature is precisely that **strong
genetic-dependency / cell-line / xenograft evidence does not translate to patients**. The rubric
must make the preclinical→clinical gap a *structural, weighted* feature, not a footnote: a target
can be a top-decile DepMap dependency and still have a negative randomized trial. The card schema
should force a "translational status" axis distinct from "preclinical strength," and the rubric
must prevent preclinical strength from inflating an overall score. This is not yet in the schema or
rubric tasks (002, 003).

**1.3 The IGF-1R history is the missing calibration check — and it should be a built-in test.**
IGF-1R is the canonical Ewing cautionary tale and the plan never names it. The real record:
IGF-1R-targeted antibodies produced tumor regression in only ~10–14% of patients with short
(~7-week) responses, resistance emerged via PI3K/AKT/mTOR bypass, and the COG AEWS1221 ganitumab
trial was **terminated in March 2019** when ganitumab failed to add benefit to standard chemo in
newly-diagnosed metastatic disease
([PMC7408058](https://pmc.ncbi.nlm.nih.gov/articles/PMC7408058/);
[Frontiers review, 2025](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2025.1667628/full)).
A target-evidence base whose rubric would have scored IGF-1R as "high-confidence, advance" in
~2010 is mis-calibrated. **Recommendation:** add a *retrospective calibration set* of historical
Ewing targets with known clinical outcomes (IGF-1R, mTOR, and the EWS-FLI1 direct-inhibition
attempts) as a fixture, and require the rubric to reproduce a defensible, appropriately-hedged
grade for them before the rubric is "done." This converts "honesty over hope" from a slogan into a
testable property. (Note: even IGF-1R is not a clean negative — a 2025 case report of durable
complete response argues for biomarker-stratified revisiting — which is itself the *kind* of
conflicting evidence the cards must hold.)

**1.4 DepMap reproducibility claims are over-trusted as written.**
The plan treats DepMap as a clean "aggregate cell-line, not patient" source and labels it as such —
correct and necessary. But it does not address the **methodological subtleties that determine
whether a "dependency" is real and Ewing-selective**: CRISPR-vs-RNAi disagreement on whether a gene
is a common vs selective dependency, copy-number/pan-lethal artifacts (Chronos/CERES correction),
and the small number of *bona fide* Ewing cell lines (often <20), which makes "Ewing-selective
dependency" statistically fragile
([CRISPR-vs-RNAi, PMC10464129](https://pmc.ncbi.nlm.nih.gov/articles/PMC10464129/);
[broadinstitute/depmap-crispr-vs-rnai](https://github.com/broadinstitute/depmap-crispr-vs-rnai)).
The card schema should record: which screen (CRISPR/RNAi), the scoring method + release, the number
of Ewing lines supporting the call, and the selectivity statistic — otherwise a "DepMap dependency"
assertion is reproducible as a *number* but not interpretable as *evidence*. "Regenerates
identically from pinned versions" (a metric in the plan) guarantees determinism, not validity.

**1.5 The research-not-advice boundary is asserted but thinly operationalized for the *research*
layer.** The patient layer has a strong blocking gate. But the medium-risk research cards are where
the boundary will actually erode: a "repurposing hypothesis" card naming an FDA-approved drug
(e.g., itraconazole as a C1GALT1/EWS-FLI1 modulator — a real preclinical finding,
[Nature Comms 2025](https://www.nature.com/articles/s41467-025-56632-0)) that hits a Ewing target
is *one screenshot away* from reading as "give your child itraconazole." The "research use only"
banner is necessary but not sufficient. Recommend: a **lexical/style guardrail** specific to
repurposing cards (no second-person, no imperative verbs, no dose/route mentions framed as
guidance, mandatory "not tested/approved in Ewing patients" stamp on any approved-drug mention),
checked by a test — not just a banner. This is a concrete gap in tasks repurpose-016 and cards-013.

**1.6 Target tractability/safety is under-weighted versus association.**
The pipeline is heavy on *association/dependency* evidence and light on *druggability/safety*. A
target can be a strong dependency and undruggable (EWS-FLI1 itself: intrinsically disordered, no
enzymatic pocket, ubiquitously expressed — the textbook "undruggable" TF,
[Cancers 2023](https://www.mdpi.com/2072-6694/15/16/4035)). The shortlist criterion should
explicitly include a **tractability axis** (small-molecule pocket, existing chemical probe/clinical
ligand, biologic/degrader feasibility) and an **on-target safety axis** (expression in normal
pediatric tissues — relevant because the EWSR1/FLI1 constituents are widely expressed). The plan
mentions DGIdb/druggability "context" but does not make tractability a graded, first-class card
field. Pharos/canSAR/Probe Miner (§2) provide exactly this and are open — they should be in-scope
inputs, not just competitors.

**1.7 Conflicting-evidence handling lacks a resolution model.**
Capturing conflicting evidence as a required field is excellent, but the plan never says what the
*overall* grade does when evidence conflicts. Does conflict cap the confidence? Force "contested"?
Two cards with identical positive evidence but one with a strong contradicting trial must not get
the same headline grade. Define a **conflict-aware aggregation rule** in rubric-003.

**1.8 License compatibility has a real, unflagged hazard: ChEMBL share-alike vs CC-BY-4.0 output.**
ChEMBL is **CC-BY-SA 3.0**. The plan commits to "track share-alike" and a CC-BY-4.0 output — but
CC-BY-SA's share-alike can be *incompatible* with redistributing a derivative under plain CC-BY-4.0
if ChEMBL content is materially incorporated into card text/values. The plan's own "quarantine"
concept may need to extend to ChEMBL-derived bioactivity values (cite-but-don't-bake-in, or release
the ChEMBL-derived layer under CC-BY-SA), not just to NC sources. This needs an explicit legal
determination in license-001, flagged now. Open Targets, DGIdb, DepMap, and PMC-OA per-article
licenses also each need pinning (Open Targets data is broadly open with quarterly releases —
[platform.opentargets.org](https://platform.opentargets.org/) — but "open" is not a license;
record the exact terms).

**1.9 Weak/under-specified metrics.**
- "Grounded+cited *trends clearly ahead* of blank-slate" is unfalsifiable — define the metric,
  judge rubric, sample, and threshold up front (LLM-judge evals drift; pre-register).
- "≥95% extraction accuracy on a random sample" omits **sample size and CI** — 95% on n=20 is
  meaningless. The open questions admit this; it should be resolved before M2, not during.
- No metric for **grading reliability** (see 1.1) or **calibration** (see 1.3).
- No metric for **coverage/recall** — the plan optimizes precision (no false claims) but a synthesis
  that silently omits the key negative trial is also a failure; add an expert-audited recall check
  ("did we miss material evidence?").

**1.10 Smaller gaps.** (a) Retraction screening via Retraction Watch — verify current reuse terms;
the Retraction Watch database is now Crossref-stewarded and broadly available, but pin the access
path. (b) ClinicalTrials.gov is "context only" — good, but trial *results/terminations* (the
IGF-1R signal) are some of the most decision-relevant evidence; ensure "context only" doesn't
exclude the negative-result signal that most calibrates a target. (c) No mention of **ontology
versioning** (EFO/MONDO/Ensembl/HGNC releases) — identifier mapping is release-sensitive and must
be pinned like data. (d) Owner/maintainer is TBD across the whole plan; the strongest guardrails
still need a human to enforce them.

---

## 2. Competitive landscape

No existing resource is "Ewing-specific, open, provenance-first, conflict-honest target-evidence
synthesis." Competition is a set of **horizontal** target/evidence platforms (broad, not
Ewing-deep, not conflict-first) and **adjacent** clinical-variant tools (patient-facing, different
job).

**Open Targets Platform** — integrates >20 sources into scored target–disease associations
(genetics, somatic mutations, known drugs, expression, animal models, pathways); release 24.12
covers ~63k genes, ~28k diseases, ~8.1M associations; REST API + bulk download; quarterly updates;
open/self-hostable. *Strengths:* the de-facto open target-evidence backbone, transparent scoring,
huge coverage. *Weaknesses:* disease-agnostic and breadth-first — no Ewing-tuned curation, no
human-graded uncertainty, **does not deliberately surface conflicting/negative evidence**, no
pediatric/translational-failure framing, no per-assertion locator-quote provenance of the kind this
plan demands.
([PMC11968318](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11968318/),
[platform.opentargets.org](https://platform.opentargets.org/))

**OncoKB** — expert-curated precision-oncology actionability (FDA/guideline levels). *Strengths:*
clinically authoritative, level-of-evidence system. *Weaknesses:* **license is the disqualifier
here** — non-commercial/restricted, so it is correctly excluded from this plan's CC-BY output;
variant-actionability focused, not target-discovery/repurposing; thin on a rare sarcoma's
preclinical landscape. ([overview via DGIdb integration,
biorxiv](https://www.biorxiv.org/content/10.1101/2020.09.18.301721v1.full))

**CIViC** — community/expert-crowdsourced clinical interpretation of cancer variants; **code MIT,
content CC0**, open API, provenance of supporting evidence; free for academic and commercial use.
*Strengths:* the cleanest licensing in the space (CC0), provenance-oriented, transparent. *Weaknesses:*
variant→clinical-significance focused (not target/repurposing discovery), sparse for rare pediatric
sarcoma, no DepMap/dependency dimension. A natural *complement and model*, not a rival.
([PMC5367263](https://pmc.ncbi.nlm.nih.gov/articles/PMC5367263/),
[Nature Genetics ng.3774](https://www.nature.com/articles/ng.3774))

**DGIdb** — aggregates drug–gene interactions and druggability categories from many sources
(incl. CIViC, GtoPdb, OncoKB, Pharos); open. *Strengths:* one-stop druggability/interaction lookup,
good identifier hygiene. *Weaknesses:* aggregation without disease-specific grading or
conflict-handling; inherits upstream license heterogeneity; not evidence-synthesis.
([NAR DGIdb 4.0](https://academic.oup.com/nar/article/49/D1/D1144/6006193))

**Pharos / TCRD (IDG program)** — the understudied-proteome resource; defines **Target Development
Levels** (Tclin/Tchem/Tbio/Tdark) over ~20k targets from 79 sources. *Strengths:* the best open
*tractability/"how-studied-is-this-target"* signal; directly fills the plan's tractability gap (§1.6).
*Weaknesses:* not disease-graded, not evidence-synthesis, no conflict handling.
([Pharos 2023, NAR](https://academic.oup.com/nar/article/51/D1/D1405/6851109),
[PMC7818358](https://pmc.ncbi.nlm.nih.gov/articles/PMC7818358/))

**DepMap (Cancer Dependency Map)** — genome-scale CRISPR/RNAi dependency + drug-sensitivity over
cell lines; open. *Strengths:* the primary genetic-dependency evidence source. *Weaknesses:*
**cell-line, not patient** (the plan handles this); CRISPR/RNAi can disagree on selective vs common
dependency; pan-lethal/copy-number artifacts; few Ewing lines → fragile selectivity (§1.4). A core
*input*, not a competitor synthesis.
([PMC10464129](https://pmc.ncbi.nlm.nih.gov/articles/PMC10464129/))

**ChEMBL** — manually-curated bioactivity (compound–target potency/selectivity); **CC-BY-SA**.
*Strengths:* gold-standard pharmacology. *Weaknesses:* share-alike license friction with a CC-BY
output (§1.8); not disease-graded. Core input.
([EBI ChEMBL](https://www.ebi.ac.uk/chembl/))

**canSAR Black (ICR)** — large open integrative cancer drug-discovery knowledgebase; ML-based
**druggability/ligandability** from 3D structure, chemistry, networks, biotherapeutic availability.
*Strengths:* best-in-class druggability assessment, cancer-focused, free. *Weaknesses:* breadth-first,
not Ewing-deep, not conflict-first evidence synthesis; verify redistribution terms before baking
its values in. A strong *input and benchmark*.
([PMC7778970](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7778970/),
[cansarblack ICR](https://cansarblack-prod2.icr.ac.uk/))

**Probe Miner** — objective, quantitative chemical-probe assessment over ~1.8M compounds / ~2,220
targets from public medicinal-chemistry data. *Strengths:* tells you whether a usable *tool
compound* exists for a target — critical reality check for "is this target actionable in the lab
today." *Weaknesses:* compound-quality scope only, "use alongside expert curation." Useful input to
the tractability axis. ([Cell Chem Biol 2018, PMC5814752](https://pmc.ncbi.nlm.nih.gov/articles/PMC5814752/))

**Reactome** — open (CC-BY-4.0) pathway knowledgebase. *Strengths:* mechanism/pathway context for
"why is this target downstream of EWS-FLI1." *Weaknesses:* pathways, not graded therapeutic evidence.
Clean-licensed mechanism input. ([reactome.org](https://reactome.org/))

**Cancer Commons / virtual molecular tumor boards** — expert panels that recommend trials/off-label
options for individual advanced-cancer patients (free). *Strengths:* real expert synthesis, patient
outcomes. *Weaknesses:* **patient-facing, recommendation-making, case-specific, not open data** —
literally the thing this project is *not*; a useful contrast that clarifies the boundary, not a
competitor. ([Nature Cancer MTB Portal](https://www.nature.com/articles/s43018-022-00332-x),
[Cancer Commons VTB, JCO](https://ascopubs.org/doi/10.1200/JCO.2022.40.4_suppl.527))

**Clinical-trials aggregators (ClinicalTrials.gov, trial-finders)** — authoritative trial registry/
results. *Strengths:* ground truth on what reached patients and what failed (the IGF-1R
termination). *Weaknesses:* not evidence synthesis or grading. Context input; *finding* trials is
the sibling `ewing-trial-finder`'s job.

**Net:** the horizontal platforms are broad and authoritative but **breadth-first, disease-agnostic,
not conflict-honest, and not provenance-to-the-quote**. None delivers a *rare-cancer-specific,
human-graded, conflict-first, fully-sourced* target-evidence synthesis with translational-failure
calibration.

---

## 3. Gaps we can fill

1. **Ewing-specific depth the horizontals lack.** Open Targets/DGIdb/canSAR are a mile wide; a
   curated EWS-FLI1/ETS-axis shortlist with hand-graded, expert-signed cards is deeper than any
   automated score for this one disease.
2. **Conflict- and failure-first synthesis.** No major resource *structurally requires* the
   contradicting/negative evidence and the *translational-failure history* (IGF-1R, mTOR) on the
   same card as the hopeful preclinical data. That honesty is the differentiated artifact.
3. **Provenance to the quote-span.** Per-assertion citation + retrieval date + source version +
   locator/quote exceeds the provenance granularity of Open Targets scores or DGIdb claims.
4. **License-clean, redistributable, CC-BY synthesis** that deliberately *excludes* OncoKB/COSMIC/NC
   sources — a redistributable open artifact others can build on without license landmines.
5. **Reproducibility as a product property.** Version-pinned sources + checksums + deterministic
   regeneration + DOI-minted releases make cards *citable and auditable*, which the live web UIs are
   not.
6. **Translational-gap framing for a pediatric rare cancer** — making "strong in cells ≠ works in
   children" a first-class, weighted feature, with pediatric on-target-safety surfaced.
7. **A reusable open rubric + pipeline** as a public good other rare cancers can adopt (the
   horizontals don't ship their internal curation method as a portable template).

---

## 4. Differentiators to win

1. **Honesty-by-construction.** Mandatory conflicting/negative evidence + retraction screen +
   preprint flagging + uncertainty grade + no-source-no-claim, all CI-enforced. The competitor that
   "never overstates and never hides the failed trial" wins trust in a community burned by hype.
2. **Translational-failure calibration (the IGF-1R test).** Build the rubric so it would have
   *appropriately hedged* IGF-1R — a property no competitor advertises. This is the credibility moat.
3. **Provenance-to-the-quote + deterministic, DOI-citable releases.** Auditable and citable in a way
   live platforms aren't.
4. **License-clean CC-BY redistributable artifact.** Usable and remixable without OncoKB/COSMIC
   restrictions — a structural advantage over richer-but-restricted resources.
5. **Rare-cancer depth with expert dual sign-off.** Human-graded, expert-signed, version-scoped
   cards beat automated disease-agnostic scores for one disease.
6. **A boundary competitors can't cross cheaply.** Cancer Commons makes recommendations (and carries
   that liability); the horizontals make scores. A *research-only, recommendation-free, fully-sourced
   synthesis* is a distinct, defensible niche.

---

## 5. Claude API leverage

**Where Claude clearly helps (assistive, human-verified):**
1. **Literature evidence extraction with provenance.** From PMC-OA full text, extract structured
   Evidence records (claim, evidence type, model system [cell line / PDX / patient], direction,
   effect, **exact quote span + location**), emitting the locator the no-source-no-claim test needs.
   Claude is strong at span-grounded extraction with "quote the sentence you used" constraints.
2. **Target dossier / card drafting.** Compose the human-readable card narrative *from already-verified
   structured evidence only* (RAG over the cleared store), with the "research use only" framing and
   per-claim citations — a drafting accelerator, never an authority.
3. **Contradiction / conflict detection.** Cross-compare extracted assertions for the same target to
   surface disagreements (cell-line positive vs trial-negative; CRISPR vs RNAi), flagging candidate
   conflicts for the required conflicting-evidence field and for expert adjudication.
4. **Structuring DepMap / Open Targets / ChEMBL evidence.** Normalize heterogeneous structured
   records into the Evidence schema, map identifiers, and draft plain-language summaries of a
   dependency statistic *with its caveats* (screen type, #Ewing lines, selectivity) auto-attached.
5. **Retrospective calibration assistant.** Help build/maintain the IGF-1R-style historical
   calibration fixture by extracting trial outcomes and pairing them to the prior preclinical signal.
6. **Eval scaffolding.** Power the grounded-vs-blank-slate LLM-judge harness (with a pre-registered
   rubric) and triage extraction-audit disagreements for the expert.

**Where Claude must NOT decide (hard limits — enforce by gate, not by prompt):**
- **No treatment, dosing, trial-enrollment, or "what should we do" output, EVER** — research framing
  only; a lexical guardrail test (§1.5) must catch advice-shaped phrasing on repurposing cards.
- **No final evidence grade without the defined rubric + human expert sign-off.** Claude may *propose*
  a tier; a credentialed reviewer assigns it. Grading reliability is measured (kappa), not assumed.
- **No fabricated or extrapolated claims.** No-source-no-claim with mandatory quote-span; any
  assertion lacking a verifiable locator is rejected, not "best-guessed." No auto-publish.
- **No license or medical/clinical-accuracy determinations.** License compatibility (esp. ChEMBL
  share-alike, NC exclusion) and clinical-accuracy/"not-advice" framing are human-verified by the
  license reviewer and (for any patient layer) the oncologist + advocate blocking gate.
- **No silent contradiction resolution.** Claude flags conflicts; the expert decides how the card
  represents them.
- Provider-neutral: keep Claude behind the thin LLM client per Hee-Lee Oss core rules; record
  extractor/model version on every assertion for reproducibility.

---

## 6. Ten concrete optimizations

1. **Specify the rubric concretely and pre-register it** (tier-combination logic, an explicit
   ordinal uncertainty scale, conflict-aware aggregation, a separate translational-status axis).
   Anchor on the open Open Targets scoring model and public ESCAT/AMP-ASCO-CAP concepts; don't
   reinvent from scratch (§1.1, §1.2, §1.7).
2. **Add an IGF-1R/mTOR retrospective calibration fixture** and make "the rubric hedges these
   appropriately" a kill-gate alongside extraction accuracy (§1.3).
3. **Measure grading inter-rater reliability (kappa), not just extraction match**, and add an
   expert-audited **recall** check ("did we miss material evidence, especially negative?") (§1.9).
4. **Make tractability + on-target pediatric safety first-class graded card axes**, ingesting
   Pharos TDLs, canSAR druggability, and Probe Miner probe-availability as cleared inputs (§1.6, §2).
5. **Enrich the DepMap evidence record**: screen type (CRISPR/RNAi), scoring method + release,
   #supporting Ewing lines, selectivity statistic — and flag low-Ewing-line/pan-lethal fragility on
   the card (§1.4).
6. **Resolve the ChEMBL CC-BY-SA vs CC-BY-4.0 compatibility question in license-001 now**, with a
   concrete release strategy (cite-only, or a separately-licensed share-alike layer) tested by the
   license-compatibility gate (§1.8).
7. **Add a repurposing-card lexical/style guardrail test** (no second-person/imperative, no
   guidance-framed dose/route, mandatory "not tested/approved in Ewing patients" stamp on any
   approved-drug mention) — beyond the static banner (§1.5).
8. **Pin ontology/ID releases (EFO/MONDO/Ensembl/HGNC) like data**, with mapping tests across
   versions, so joins are reproducible and don't silently drift (§1.10).
9. **Pre-register the grounded-vs-blank-slate eval** (metric, judge rubric, sample, threshold) and
   **fix the extraction-audit sample size + CI** before M2 (§1.9).
10. **Ensure ClinicalTrials.gov ingestion captures trial results/terminations**, not just registry
    metadata — the negative/terminated-trial signal is the highest-value calibration evidence (§1.10).

---

## 7. Parallel & perpendicular spin-offs

- **`ewsr1-fli1-knowledge-graph` (sibling, named pivot home).** The target cards are nodes; the KG
  supplies mechanism edges (EWS-FLI1 → downstream dependency → drug). Share the schema and provenance
  layer; the cards become a graph view. Also the designated mothball/pivot destination if no
  beneficiary is secured by ~2027-03-31.
- **`ewing-biomarker-evidence-cards` (sibling).** Same provenance/grading machinery applied to
  predictive/prognostic biomarkers (e.g., the proteomic predictors in the IGF-1R meta-analysis).
  Backlog task biomarker-021 already routes here.
- **`ewing-immunotherapy-target-catalog` (sibling).** Surface/antigen targets (e.g., the low-
  immunogenicity problem of EWS-FLI1 reframes the value of surface antigens). Backlog immuno-022.
- **`drug-target-evidence-cards` (generalized).** The card schema + rubric extracted as a
  cross-disease format.
- **Generalized rare-cancer target-evidence engine (rarecancer-025).** The pipeline + open rubric as
  a portable template — the highest-leverage public good (rare cancers share the thin-evidence,
  hype-prone profile). Each new disease = a curated shortlist + cleared sources + expert reviewer.
- **An MCP server for researchers (perpendicular).** Read-only MCP exposing the cleared, graded,
  provenance-bearing evidence base (query by target/drug/evidence-type, always returning citations +
  uncertainty + conflict + "research use only"). Lets researchers' own agents pull *grounded,
  license-clean* Ewing evidence instead of hallucinating — a natural extension of backlog api-023,
  and a distribution channel that amplifies the provenance moat. Must inherit every guardrail (no
  advice, provenance on every field).

---

## 8. Open questions for the maintainer

1. **What is the actual grading rubric?** Will you adapt an existing open framework (Open Targets
   scoring / ESCAT / AMP-ASCO-CAP) or author a new one — and how do you measure its *reliability and
   calibration*, not just extraction accuracy?
2. **Will you build the IGF-1R/mTOR calibration fixture** and gate the rubric on it? If not, how do
   you defend against the exact over-confidence that the real Ewing record demonstrates?
3. **How is the ChEMBL CC-BY-SA obligation reconciled with a CC-BY-4.0 output** — cite-only,
   separately-licensed layer, or exclusion? (Needs a determination, not a "track it.")
4. **Is tractability/druggability + pediatric on-target safety in scope as a graded axis** (pulling
   Pharos/canSAR/Probe Miner), or deferred? Association-only cards risk recommending undruggable
   targets.
5. **How do you handle DepMap's small Ewing-cell-line count and CRISPR/RNAi disagreement** in the
   evidence record and on the card?
6. **Extraction-audit sample size + CI, and the grounded-vs-blank-slate eval's pre-registered
   threshold** — what exactly are they?
7. **Who is the maintainer/owner**, and who enforces the gates? Every guardrail assumes a human; all
   roles are currently TBD/TO BE SECURED.
8. **M5 go/no-go and de-duplication with `ewing-family-guide`** — pursue the patient layer here, or
   defer entirely?
9. **Does the MCP/API distribution channel get built**, and if so how does it carry the no-advice +
   provenance guardrails to downstream agents?
