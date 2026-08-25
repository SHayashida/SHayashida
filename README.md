<p align="center">
  <img src="assets/header.svg" alt="Shunya Hayashida - technical accountability, AI assurance, and formal verification research" width="100%" />
</p>

<p align="center">
  <a href="https://orcid.org/0000-0002-5019-3758"><img src="https://img.shields.io/badge/ORCID-0000--0002--5019--3758-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID" /></a>
  <a href="https://www.researchgate.net/profile/Shunya-Hayashida"><img src="https://img.shields.io/badge/ResearchGate-Profile-00CCBB?style=flat-square&logo=researchgate&logoColor=white" alt="ResearchGate profile" /></a>
  <a href="https://papers.ssrn.com/sol3/cf_dev/AbsByAuth.cfm?per_id=9824132"><img src="https://img.shields.io/badge/SSRN-Author_Page-154881?style=flat-square" alt="SSRN author page" /></a>
  <a href="https://zenodo.org/search?q=metadata.creators.person_or_org.name%3A%22Hayashida%2C%20Shunya%22&l=list&p=1&s=10&sort=bestmatch"><img src="https://img.shields.io/badge/Zenodo-Research_Records-1682D4?style=flat-square&logo=zenodo&logoColor=white" alt="Zenodo research records" /></a>
  <a href="https://github.com/SHayashida?tab=repositories"><img src="https://img.shields.io/badge/Open_Source-Research_Artifacts-181717?style=flat-square&logo=github" alt="Open-source research artifacts" /></a>
</p>

## Research Focus

**I build formal and empirical tools for technical accountability: determining when AI-mediated decisions, evaluation outputs, and software-repair recommendations can be safely reported outside the representation that produced them.**

My research sits at the intersection of **Technical Accountability, AI Assurance, and formal verification**. I work on explicit claim boundaries, evidence-carrying evaluations, representation-sensitive repair, and reproducible assurance artifacts for conclusions that travel across models, datasets, software interfaces, organizations, or policy settings.

I am orienting this work toward **Researcher / Research Engineer** roles in AI assurance, safety evaluations, technical policy, and accountable AI systems at frontier or frontier-adjacent AI organizations.

## Target Direction

I am not currently optimizing for short-horizon LLM application demos. My near-term priority is to consolidate this line into peer-reviewed papers and, if the fit is right, a doctoral research program. The intended positioning is applied formal verification / software engineering for AI assurance: making claims, evaluations, repair recommendations, and governance artifacts technically inspectable before they are used in product, policy, or institutional settings.

## Current Research

### Technical Accountability for Reportable Repair Explanations

**Current paper:** [*Reportability Contracts for Repair Explanations in Finite Social Choice From Raw Non-Canonicity to Contract-Relative Reporting*](https://ssrn.com/abstract=7019100) (M3, SSRN, June 27, 2026).

The central question is when a low-level technical repair can be compressed into a higher-level explanation without changing what is justified. The work makes invariance, grouping, evidence, and scope contracts explicit, so a report can state what it preserves, what it omits, and where its validity stops.

The original discovery case was finite social choice (Sen24). It is now one originating case for a broader AI-assurance problem that also appears in formal software repair, safety evaluations, and AI governance: a technically valid output is not automatically a safely reportable conclusion.

## Hiring Signal

| Signal | Evidence |
|---|---|
| **Formal verification and repair assurance** | [Dafny finite audit](https://github.com/SHayashida/dafny-m3-repair) measures caller/callee and implementation repairs under local and closed-world scopes, with independent recomputation, fault injection, and integrity manifests. |
| **Evaluation reportability** | AI poker abstraction-contract work shows how a report-level exploitability claim can fail to determine the system-level claim without an explicit mapping contract. |
| **Governance-to-assurance translation** | AI Audit Control Matrix turns governance claims into reviewable controls, evidence, test procedures, approval logic, and assurance limits. |
| **Research infrastructure judgment** | TruthWeave prototypes claim-source bindings, admissibility rules, reviewer packets, provenance gates, and executable verification paths. |

## Core Work

<table>
  <tr>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/SHayashida/dafny-m3-repair">Dafny Repair Assurance</a></h3>
      <p>An executable finite audit of contract and implementation repairs, with local versus closed-world compatibility checks and measured reportability boundaries.</p>
      <p><code>Dafny 4.11</code> <code>SMT verification</code> <code>pytest</code></p>
    </td>
    <td width="33%" valign="top">
      <h3><a href="https://ssrn.com/abstract=6842485">Abstraction Contracts</a></h3>
      <p>Evaluation-assurance research showing how a report can fail to determine the system-level claim without an explicit abstraction contract.</p>
      <p><code>AI assurance</code> <code>evaluation claims</code> <code>reportability</code></p>
    </td>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/SHayashida/TruthWeave">TruthWeave</a></h3>
      <p>Research infrastructure for claim-source bindings, admissibility rules, reviewer packets, provenance gates, and executable verification.</p>
      <p><code>research infrastructure</code> <code>provenance</code> <code>verification</code></p>
    </td>
  </tr>
</table>

## AI Assurance Applications

The reportability problem applies wherever an AI or software system emits a conclusion that someone else must rely on. An evaluation score, exploitability report, model-risk claim, repair recommendation, or oversight conclusion can fail to travel unless its representation, evidence, transformation, and scope are explicit.

My applied work therefore focuses on artifacts that an evaluator, governance team, or technical policy group can inspect:

- what representation produced the result;
- what mapping permits the result to be reported outside that representation;
- what evidence is admissible;
- what independent checks were run;
- what remains outside the claim boundary.

## Originating Case: Sen24

<p align="center">
  <img src="assets/sen24-roadmap.svg" alt="Sen24 research roadmap from audited base case to governance synthesis" width="100%" />
</p>

Sen24 uses the fixed case of **2 voters and 4 alternatives** as the originating audited laboratory in which the reportability problem was discovered. It provides the formal basis for separating proof, witness, representation, repair, transfer, and reporting boundaries; it is not presented here as the primary application domain.

**Program status:** M1, M1.5, M2, and M3 are public; M2.1 is research-complete with its paper not yet public. M1 is on jxiv, and M1.5, M2, and M3 are on SSRN.

| Milestone | Central question and contribution | Corresponding paper or artifact | Current state |
|---|---|---|---|
| **M1: Audited base case** | Can the SAT/UNSAT frontier be mapped with explicit semantic, encoding, proof, witness, and audit boundaries? Establishes the finite Sen24 laboratory and its audit contract. | [*Mapping the SAT/UNSAT Frontier of Sen's Liberal Paradox at n=2, m=4*](https://doi.org/10.51094/jxiv.3383) | Research complete; preprint published on jxiv |
| **M1.5: Representation-sensitive repair** | Do equivalent encodings yield the same repair explanation? Shows that repair explanations need not be canonical even under clause-equivalent encodings. | [*Repair Explanations are Not Canonical under Clause-Equivalent Encodings*](https://doi.org/10.2139/ssrn.6842738) | Research complete; published on SSRN on June 12, 2026 |
| **M2: Proof-layer transfer** | What transfers from Sen24 to the finite family? Kernel-checks a semantic lift while proving a scope wall: the base-case CNF witness and audit contract do not automatically transfer. | [*A Finite Semantic Obstruction Basis for Sen's Liberal Paradox*](https://ssrn.com/abstract=6869000) · [reproducibility snapshot](https://doi.org/10.5281/zenodo.20468650) | Research complete; published on SSRN on June 23, 2026 |
| **M2.1: Dimensional sensitivity** | Where does the M1.5 non-canonicity witness survive? It persists when alternatives expand from `(2,4)` to `(2,5)`, while the strong clause-multiset-equivalence shield stops along the voter dimension at `(3,4)`. | [Two-sided M2.1 result note](https://github.com/SHayashida/Sen-Lean4/blob/main/docs/m2_1_status_summary.md) | Research complete; paper not yet public |
| **M3: Reportability contracts** | Under which explicit grouped-invariance and scope conditions can representation-sensitive repair claims become reportable? | [*Reportability Contracts for Repair Explanations in Finite Social Choice From Raw Non-Canonicity to Contract-Relative Reporting*](https://ssrn.com/abstract=7019100) | Research complete; published on SSRN on June 27, 2026 |
| **M4: Governance synthesis** | Under which delegation and abstraction contracts is auditability preserved when AI systems participate in institutional decisions? Connects the formal program to AI governance. | Synthesis paper planned; title and claim boundary not yet frozen | Planned theorem and paper |

The research arc is:

```text
audited finite base case
  -> negative discovery: repair depends on representation
  -> transfer map: what lifts and where the witness boundary stops
  -> M3 reportability contracts for representation-sensitive repair claims
  -> governance synthesis: preserving auditability under AI-assisted delegation
```

This structure separates two questions that are often conflated: **what a formal result proves**, and **what evidence permits that result, explanation, or repair to be reported outside its original representation**.

## Selected Research Outputs

- **Mapping the SAT/UNSAT Frontier of Sen's Liberal Paradox at n=2, m=4: An Auditable Possibility Atlas with Proof- and Witness-Carrying Evidence** (2026)<br>
  Establishes the audited Sen24 base case across 32 axiom configurations, separating semantic proof, CNF audit, UNSAT evidence, and validated SAT witnesses. [jxiv](https://doi.org/10.51094/jxiv.3383)

- **Repair Explanations are Not Canonical under Clause-Equivalent Encodings: Evidence from the Sen24 Base Case** (June 12, 2026)<br>
  Demonstrates that clause-equivalent encodings can support different repair explanations, making the representation contract part of the reportable claim. [SSRN](https://doi.org/10.2139/ssrn.6842738)

- **A Finite Semantic Obstruction Basis for Sen's Liberal Paradox: A Kernel-Checked Proof-Layer Bridge and Its Artifact Boundary** (June 2, 2026)<br>
  Separates kernel-checked proof-layer transfer from the artifact boundary required before a finite witness or audit contract can be reported at family scale. [SSRN](https://ssrn.com/abstract=6869000)

- **Reportability Contracts for Repair Explanations in Finite Social Choice From Raw Non-Canonicity to Contract-Relative Reporting** (June 27, 2026)<br>
  Establishes contract-relative conditions under which representation-sensitive repair explanations can be reported, turning raw non-canonicity into an explicit reporting problem. [SSRN](https://ssrn.com/abstract=7019100)

- **Dafny M3 Repair Audit** (2026)<br>
  An executable finite assurance artifact that measures repair candidates under declared scopes, independently recomputes its evidence, and reports where contract-relative exactness holds or fails. [Repository](https://github.com/SHayashida/dafny-m3-repair)

<details>
<summary>Additional publication records</summary>

- **Abstraction Contracts and Report-Level Non-Determinacy of Exploitability Claims** (May 27, 2026)<br>
  Uses AI poker evaluation as a case study to show why an abstract report alone does not determine original-game exploitability, and specifies the additional contract needed for an auditable claim. [SSRN](https://ssrn.com/abstract=6842485)

- **自律遂行型 AI のシステミックリスクに対する権限制御型ガバナンス - モデル規制の補完としての権限構成単位アプローチ** (2026)<br>
  Proposes the authority-configuration unit as a governance object for delegated execution, system connections, re-delegation, and impact scope. [Title and abstract record](https://www.researchgate.net/publication/403772277_zilusuixingxing_AI_noshisutemikkurisukuniduisuruquanxianzhiyuxinggabanansu-moderuguizhinobuwantoshitenoquanxiangouchengdanweiapurochi)

- **Making the Host Rule Explicit in Monty Hall-Type Problems: A Pedagogical Note** (2026)<br>
  Models the host protocol explicitly to distinguish probabilistic problems that share a verbal surface form but imply different posteriors. [SSRN](https://doi.org/10.2139/ssrn.6463484)

Complete publication records: [ResearchGate](https://www.researchgate.net/profile/Shunya-Hayashida) / [ORCID](https://orcid.org/0000-0002-5019-3758) / [SSRN](https://papers.ssrn.com/sol3/cf_dev/AbsByAuth.cfm?per_id=9824132) / [Zenodo](https://zenodo.org/search?q=metadata.creators.person_or_org.name%3A%22Hayashida%2C%20Shunya%22&l=list&p=1&s=10&sort=bestmatch)

</details>

## Applied Assurance Output

[AI Audit Control Matrix](https://github.com/SHayashida/AI-Audit-Control-Matrix) is an applied assurance artifact: a bounded accountability architecture for connecting AI governance claims to controls, evidence, test procedures, approval logic, monitoring, retest logic, and assurance limits.

## Research Method

```text
social or governance question
  -> explicit representation and abstraction contract
  -> formal, computational, or evidence-bearing artifact
  -> adversarial review and reproducible checks
  -> bounded conclusion with disclosed limits
```

My responsibility is to formulate the question, define the contract, choose admissible evidence, design independent checks, inspect failure cases, and state the boundary of the claim. The resulting artifacts use **Dafny, Python, Lean 4, SMT and SAT/LRAT verification, structured research pipelines, schemas, CI, and provenance records** where they improve inspectability.

I prefer artifacts that expose their own limits: proof boundaries, negative cases, source requirements, reproducible commands, observability constraints, and assurance ceilings.

I use AI-assisted development extensively to turn research specifications into code, formalizations, tests, and documentation. AI assistance is part of the method, not evidence that a result is correct.

## Collaboration

I am interested in focused research collaborations and future research roles at the intersection of:

- formal verification and software engineering for technical accountability and AI assurance
- safety evaluations, reportability, and evidence-carrying evaluation claims
- AI-mediated institutional decision-making and governance artifacts
- agentic AI authority, oversight, and auditability architecture
- translation of formal results into technical notes, evaluation protocols, and policy-relevant artifacts

For research context and publication identity, see [ResearchGate](https://www.researchgate.net/profile/Shunya-Hayashida), [ORCID](https://orcid.org/0000-0002-5019-3758), [SSRN](https://papers.ssrn.com/sol3/cf_dev/AbsByAuth.cfm?per_id=9824132), and [Zenodo](https://zenodo.org/search?q=metadata.creators.person_or_org.name%3A%22Hayashida%2C%20Shunya%22&l=list&p=1&s=10&sort=bestmatch). For implementation details, start with the repositories above.

<p align="center">
  <sub>Research should not only produce answers. It should make clear what permits those answers to be trusted.</sub>
</p>
