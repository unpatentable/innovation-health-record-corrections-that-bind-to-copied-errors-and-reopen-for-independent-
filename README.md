# Health-Record Corrections That Bind to Copied Errors and Reopen for Independent Evidence

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Human-Centered Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies)
**Subdomain:** [Knowledge Representation](https://unpatentable.org/innovation/?domain=human-centered-technologies&subdomain=knowledge-representation)

---

### Why We Invented This Technology
Patients live with wrong diagnoses, medication lists and histories in their own charts. In a [2020 JAMA Network Open survey](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7284300/) of 22,889 US patients who had read their visit notes, about 1 in 5 reported finding a mistake and roughly 40% of those called it serious; these are patient-perceived errors, not verified ones, but at that rate every 10 million note-readers would include about 2 million who find a mistake. The harm ranges from annoyance to wrong or delayed treatment, and it may worsen as AI tools reuse old text: a 2026 Lancet Digital Health study, seen here through [a secondary report](https://www.textbookofdigitalhealth.com/news/2026-02-09-llm-medical-misinformation.html), found that nine leading models often repeated false claims when they were written like ordinary charting. The new opening is [work in JAMIA (Lu et al., December 2026)](https://academic.oup.com/jamia/advance-article-abstract/doi/10.1093/jamia/ocag183/9163930), in which language models proposed and then context-checked contradictions across 3,000 hospital discharge summaries, making it plausible to search narrative records for conflicting facts at scale. That work is formative and still struggles with timing and changing diagnoses. Data standards can already [record the provenance of a correction](https://healthcaresecprivacy.blogspot.com/2026/01/tracking-patient-data-corrections.html), but our limited search found no deployed tool that carries a patient's correction through to every copy, paraphrase and AI summary. If nothing changes, a fixed error can survive in downstream copies and keep shaping care.

### The Innovation
## Abstract
Correcting one chart entry rarely corrects its copies. This invention attaches a correction to the disputed statement's line of descent, not to a location or a diagnosis code. It hides the disputed fact and compares only the incidental details left behind, such as stale time phrases, misspellings and list order, to find copies. An origami rule then separates repetition from evidence: folding adds layers, never paper. Statements with no surviving independent observation are corrected together, with the original text preserved. A persistent "crease" catches later copies but reopens when new evidence arrives. Other clinics can decrypt the correction only if they already hold a sufficiently detailed copy of the error.

## Background & Prior Work
US20170039326A1 detects and risk-scores copied passages in medical documents. Truth-discovery research, notably Dong, Berti-Equille and Srivastava (2009), infers copying between sources from shared false values. Truth-maintenance systems (Doyle, 1979) withdraw conclusions when their justifications fail. HL7 FHIR Provenance records declared origins, HL7's patient-corrections guide standardises requests, and 45 CFR 164.526 governs amendments. Fuzzy labeled private set intersection releases a label to parties holding a near match.

Each covers one part. Copy detectors do not decide what survives a correction, declared provenance is missing from retyped text, and truth maintenance assumes known justifications. This concept infers descent without assuming the disputed fact is false, then uses that descent to decide whether each later reappearance is a copy, new evidence or unsupported.

## Competitive Landscape & Strategic Edge
Electronic health record vendors offer copy-paste attribution and addenda, health information exchanges distribute documents, and documentation-integrity tools flag cloned text. These generally treat a correction as an edit to a document. Two blind spots follow. First, ten notes repeating one mistake can look like ten confirmations, especially to an AI summariser. Second, blocking the wrong diagnosis outright would also block a correct diagnosis made years later. Binding the correction to ancestry addresses both. The advantage is practical: the method works on existing text, orders and laboratory identifiers, needs no historical provenance metadata, and can start inside one organisation before any exchange partner joins.

## Core Concept
**Fold model.** Each statement about the disputed fact is treated as a layer of paper. Three origami properties become operating rules. Folding conserves paper, so more layers do not mean more evidence. Aligned layers can be cut once, so one verified decision can correct a whole stack. Creases persist, so the record "remembers" the correction. The system reports a fold ratio: statements asserting the fact divided by independent observations supporting it. Forty-one statements resting on one observation give a ratio of 41.

**Step 1: Tuck the fact away.** Existing clinical language tools split notes, letters, lists and AI summaries into statements and extract typed details.
- *Print* is anything two careful clinicians could independently report because it is true: diagnosis, side of body, true onset date.
- *Grain* is incidental: misspellings, unusual abbreviations, neighbouring-item order, odd rounding, distinctive phrases and frozen time expressions. "Three weeks ago", repeated in a note written months later, is grain.

Print is masked. This inverts normal search: matching diagnoses cannot prove copying, because independent clinicians would also agree on a true fact.

**Step 2: Infer descent without labels.** For grain type *g*, let *q* be the background probability of the observed value, given the clinical concept and note template. It is estimated from local records with smoothing. Let *μ* be the probability that copying or rewording changes that type. For an earlier statement *i* and later statement *j*, the descent score in bits is:

D(i,j) = Σ match: log₂[((1−μ)+μq)/q] + Σ mismatch: log₂ μ

Expectation-maximisation learns *μ* from unlabelled statement pairs, starting at 0.2–0.3. Missing details score zero, correlated details count once, and each contribution is capped at 12 bits. Descent is accepted when D ≥ 10 + log₂(m), where *m* is the number of earlier candidates and the author could plausibly have accessed the source. For 200 candidates the threshold is 17.6 bits. If the background model is correct, the chance of any false ancestor is at most 2⁻¹⁰, about 0.1% per statement.

*Illustration:* with μ = 0.3, matches on a misspelling (q = 1/2,000), a list order (1/500) and a frozen time phrase (1/50), plus one mismatch, score about 22.3 bits and pass. Similar statements with no access path between them are joined to an inferred hidden parent, which contributes no evidence.

**Step 3: Unfold the evidence.** Observation roots are distinct acts of measurement or examination, identified by specimen, imaging accession, device reading or signed examination. Descent edges connect copies. Action edges connect a diagnosis to what it caused: metformin ordered because of a diabetes label inherits that label and cannot confirm it. A later HbA1c result is a new root, even if the label prompted the test, because the label did not determine its value. Interpretations written with knowledge of the label go to human review.

Remove the disputed root and any observation shown to be invalid, then trace forward from the remaining roots relevant to the fact:
- **Collapsed:** reachable only through the disputed root.
- **Independently supported:** reachable from a surviving root.
- **Orphan:** no root found. It counts neither as a copy nor as evidence.

Because support must start at a root, a loop such as "diabetes → metformin → diabetes" cannot support itself.

**Step 4: One cut.** A qualified clinician reviews the unfolded view and signs a decision; the software never decides truth. Confirming the correction attaches a linked overlay to every collapsed statement. Original text, author and date remain in history, but the claim leaves active lists, decision support and AI retrieval. Summaries built from it are regenerated. Allergies and other designated safety-critical items stay visible with a warning until individually confirmed. Overturning the decision reverses every overlay.

**Step 5: Keep the crease.** The system stores the refuted lineage's grain, the decision and all roots already examined. Every incoming statement of the same fact passes one gate:

| Finding | Action |
|---|---|
| Descends from refuted lineage, no unexamined root | Apply correction and notify author |
| Contains an unexamined relevant root | Suspend correction and send for review |
| Neither | Show with warning and request a source |

Re-citing a rejected specimen does not reopen the case; a new specimen does.

**Step 6: Send a letter only error-holders can open.** Broadcasting "this patient does not have condition X" would reveal the allegation to clinics that never saw it. Instead, the sender fills 16 typed slots with normalised details from the erroneous statement, both print and grain, using random filler for blanks. For each of the 4,368 five-slot combinations, it wraps the message key using an oblivious pseudorandom function (RFC 9497). The exchange operates this function without seeing the inputs. Combinations with less than 40 bits of joint surprisal, given the concept, are replaced by random data. At 48 bytes each, the packet is about 210 KB.

A recipient tests its own statements. One with 12 populated slots needs at most 792 combinations, so a cap of 50,000 evaluations per clinic per packet covers about 63 such statements. Guessing all five details together requires an online query per attempt, limiting blind success to roughly 5 × 10⁻⁸ at the 40-bit floor. One detailed copy unlocks the correction; the clinic then runs Steps 1–5 locally to find its vaguer descendants. Separate packets cover major reworded branches.

## Physics & Logical Feasibility
The design is software-only and uses established operations: probabilistic matching, expectation-maximisation, graph reachability and standard cryptography. Two thousand statements produce about two million pairs, a modest computation. Fifty thousand oblivious evaluations should take seconds to minutes of server time (estimate). Origami supplies the rules of conservation, alignment and memory; no claim is made that text obeys paper geometry.

The false-ancestor bound depends on accurate background probabilities and adequately handled correlations, so it must be calibrated on real records. Absence of detected copying is never treated as proof of independence. The privacy bound assumes attackers lack side knowledge of the slot details; a clinic that already knows several faces fewer than 40 bits of uncertainty. Heavily compressed statements may be untraceable and must remain orphans.

## Implementation Readiness & Key Constraints
Planning estimates for the project team, totalling about $6.5 million:
1. **Months 0–9, $1.5M:** build the extractor and scorer; test planted errors in de-identified corpora such as MIMIC-IV-Note.
2. **Months 9–20, $2M:** run silently at one health system, comparing lineages with copy-paste audit logs and clinician review.
3. **Months 20–32, $2M:** activate corrections, starting with low-risk history items; add the AI-retrieval gate.
4. **Months 32–42, $1M:** pilot sealed corrections among three organisations through an existing exchange.

Suggested release gates are at least 99% precision for automatic correction and no unreviewed suppression of statements carrying new roots in testing. Main dependencies are write-time integration, reliable specimen identifiers, consistent normalisation between sites, and clinician time for adjudication.

## Utility & Purpose
Patients currently may have to pursue the same mistake through each clinic, letter and summary. This system would give them one dispute, one evidence view and one verified decision that follows the error. It suits wrong-patient entries, misread histories, discontinued medicines listed as current, and suspected diagnoses that hardened into confirmed ones. Clinicians see whether a claim has many observations or merely many repetitions. Records staff receive a bounded worklist instead of searching manually. Patients with stigmatizing or insurance-relevant errors benefit from a correction that avoids openly announcing the mistake to organisations that never held it.

## Potential Applications & Impact
Within healthcare, the evidence view could support medication reconciliation, problem-list cleaning, referral intake and AI-summary auditing. Research databases could use fold ratios to down-weight diagnoses supported only by repetition. The same gate could serve child-welfare files, credit records, scientific citation chains and organisational knowledge bases, where repeated claims are easily mistaken for corroboration.

The broader contribution is a knowledge-representation primitive: a correction with ancestry, memory and explicit conditions for reopening. That could change how AI systems handle retraction, since deleting one source does not remove its paraphrases, while banning a proposition prevents legitimate relearning. If widely adopted, records could distinguish "often stated" from "independently observed" as a routine field.

## Market/Adoption Feasibility (If Applicable)
Health systems are the likely first buyers, motivated by safety, amendment workload and AI-documentation risk. Single-site deployment delivers value before network adoption, which avoids a cold-start problem. The software can run beside the record system through FHIR interfaces, although write-time gating may require vendor cooperation. Commodity servers should suffice; integration, validation and clinical review will dominate cost. Exchanges need only add an oblivious-function service and carry a roughly 210 KB attachment per branch. Barriers include vendor access, uneven identifiers and concern about hiding clinical content. Open publication, warning-only operation and a visible audit trail would ease adoption.

## Risk & Counterarguments
The gravest failure is hiding a true diagnosis. Safeguards are human adjudication, preserved originals, warning-only treatment of safety-critical items, and automatic reopening. Shared templates could imitate copying, so template-conditioned probabilities are essential. Rare phrases habitually used by one clinician may also mislead; author-specific baselines should reduce this. A fabricated or mislabelled observation could reopen a correction, but only into review. Recipients still learn that some correction exists; decoy packets can obscure this. Clinics unable to unlock a packet need a consent-based human contact route. The system supplements, and does not replace, legal amendment duties, and automatic suppression may attract medical-device regulation in some jurisdictions.

## Open Questions & Future Research Directions
How much grain survives translation, dictation and AI summarisation? Which detail types remain stable between record vendors? Can scores be calibrated fairly for small clinics with little background data, perhaps using shared aggregate frequencies? How should partially correct claims be divided, such as a right diagnosis with a wrong date? Researchers should measure whether fold ratios improve clinical judgement or create excessive distrust of well-established histories. Further work could reduce packet size with newer fuzzy-matching protocols, formalise leakage when attackers hold side information, and require AI writers to emit observation-root identifiers, reducing dependence on inferred descent.

## Novelty Threshold Justification
**Medium Novelty**, a cross-domain synthesis with a distinct central mechanism. Closest art is [US20170039326A1](https://patents.google.com/patent/US20170039326A1/en) for clinical copy detection, [truth-discovery copy detection](https://arxiv.org/pdf/1505.02463), Doyle's truth maintenance, and [fuzzy labeled matching](https://arxiv.org/pdf/2606.27803). Reachability, likelihood scoring and private matching are not claimed as new. What appears new is their specific coupling: descent inferred with truth-bearing content masked; a correction bound to that inferred lineage; a three-way gate that resists copies yet yields to unexamined observations; and correction delivery unlocked by details of the error itself. The searches found no disclosure of this coupling, but they were limited, excerpt-based and not a legal clearance.

## References & Prior Art Checks
- Dong, Berti-Equille, Srivastava, PVLDB 2009, source dependence.
- Doyle, "A Truth Maintenance System," 1979.
- Fellegi and Sunter, "A Theory for Record Linkage," 1969.
- Demaine, Demaine, Lubiw, fold-and-cut research.
- RFC 9497; HL7 FHIR Provenance; 45 CFR 164.526.
- [Survey on Truth Discovery](https://arxiv.org/pdf/1505.02463)
- [Fuzzy Private Matching](https://eprint.iacr.org/2007/363.pdf)
- [Fuzzy vaults for record linkage](https://ceur-ws.org/Vol-2840/paper14.pdf)
- [Provenance-conditioned clinical verification](https://www.mdpi.com/2227-9032/14/24/4279)

**Prior art searched:**
1. Query: "propagate correction of erroneous diagnosis across copied clinical notes and other providers' records, provenance lineage of copy-paste statements, electronic health record error correction patent"
   - Used: [US20170039326A1](https://patents.google.com/patent/US20170039326A1/en); [Copy-Forward Errors in Electronic Records](https://kpsgill.com/policy/copy-forward-errors-in-electronic-records/), which describes the uncorrected-copy problem and manual tracing.
2. Query: "fuzzy vault OR threshold secret sharing encrypted correction or retraction notice only recipients already holding the erroneous health record statement can decrypt, oblivious PRF private matching"
   - Used: [Fuzzy Labeled PSI](https://arxiv.org/pdf/2606.27803); [Fuzzy Private Matching](https://eprint.iacr.org/2007/363.pdf); [fuzzy vaults for record linkage](https://ceur-ws.org/Vol-2840/paper14.pdf).
3. Query: "truth discovery copy detection shared errors independent sources lineage-bound retraction re-assertion new evidence reopens correction, truth maintenance dominator provenance graph clinical record echo circular evidence diagnosis"
   - Used: [Survey on Truth Discovery](https://arxiv.org/pdf/1505.02463); [provenance-conditioned verification](https://www.mdpi.com/2227-9032/14/24/4279); [shared-memory conflict resolution](https://arxiv.org/pdf/2611.41382), which links provenance and truth maintenance.

Search results were reviewed as excerpts, not full documents. Items without links are from model recall.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/health-record-corrections-that-bind-to-copied-errors-and-reopen-for-independent-evidence)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-health-record-corrections-that-bind-to-copied-errors-and-reopen-for-independent-evidence)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-health-record-corrections-that-bind-to-copied-errors-and-reopen-for-independent-evidence)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Health-Record-Corrections-That-Bind-to-Copied-Errors-and-Reopen-for-Independent-Evidence.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Health-Record-Corrections-That-Bind-to-Copied-Errors-and-Reopen-for-In.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Health-Record-Corrections-That-Bind-to-Copied-Errors-and-Reopen-for-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/ydTNWeuBTAN0JrjazwbQ5gNQ4WXlgA5rFKISbU2D9Rw)
- [View Implementation Guide on Arweave](https://arweave.net/V-o6rJqCIEimYJY5Oj7P1UNObq18Z1ZAW_nF3JQKRrg)

**Suggested Citation:**
> Unpatentable.org (2026). *Health-Record Corrections That Bind to Copied Errors and Reopen for Independent Evidence.* Defensive Publication Series.
> https://unpatentable.org/innovation/health-record-corrections-that-bind-to-copied-errors-and-reopen-for-independent-evidence

---

```json
{
  "domain": "Human-Centered Technologies",
  "subdomain": "Knowledge Representation",
  "published": "2026-12-26",
  "arweave_main_tx": "ydTNWeuBTAN0JrjazwbQ5gNQ4WXlgA5rFKISbU2D9Rw",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "V-o6rJqCIEimYJY5Oj7P1UNObq18Z1ZAW_nF3JQKRrg",
  "value_unlocked": "$6B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
