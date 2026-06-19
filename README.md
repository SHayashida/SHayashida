<p align="center">
  <img src="assets/header.svg" alt="Shunya Hayashida - abstraction contracts for auditable social choice and AI-mediated governance" width="100%" />
</p>

<p align="center">
  <a href="https://orcid.org/0000-0002-5019-3758"><img src="https://img.shields.io/badge/ORCID-0000--0002--5019--3758-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID" /></a>
  <a href="https://www.researchgate.net/profile/Shunya-Hayashida"><img src="https://img.shields.io/badge/ResearchGate-Profile-00CCBB?style=flat-square&logo=researchgate&logoColor=white" alt="ResearchGate profile" /></a>
  <a href="https://papers.ssrn.com/sol3/cf_dev/AbsByAuth.cfm?per_id=9824132"><img src="https://img.shields.io/badge/SSRN-Author_Page-154881?style=flat-square" alt="SSRN author page" /></a>
  <a href="https://zenodo.org/search?q=metadata.creators.person_or_org.name%3A%22Hayashida%2C%20Shunya%22&l=list&p=1&s=10&sort=bestmatch"><img src="https://img.shields.io/badge/Zenodo-Research_Records-1682D4?style=flat-square&logo=zenodo&logoColor=white" alt="Zenodo research records" /></a>
  <a href="https://github.com/SHayashida?tab=repositories"><img src="https://img.shields.io/badge/Open_Source-Research_Artifacts-181717?style=flat-square&logo=github" alt="Open-source research artifacts" /></a>
</p>

## Research Focus

**I study abstraction contracts for auditable social choice and AI-mediated governance.**

My work asks what must remain explicit when social decisions are converted into formal models, datasets, AI reports, repairs, or delegated actions. The core concern is **reportability**: when is a claim safe to state outside the representation that produced it?

## Current Flagship

### Reportability Contracts for Representation-Sensitive Repair Claims in Social Choice

**Status:** M3 working paper / theorem note in preparation.

This project builds on the completed Sen24 sequence through M2.1. The negative results show that repair explanations and witness claims can depend on representation and dimension. The M3 goal is to identify positive conditions under which repair claims become reportable: what invariance, grouping, evidence, and scope contracts are sufficient for a social-choice repair claim to travel without hiding the value judgments that made it possible.

The broader point is governance-facing: AI-mediated institutions should not merely output recommendations or explanations. They should make clear which representation was used, which repair was selected, what evidence supports the claim, and where the claim stops.

## Core Work

<table>
  <tr>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/SHayashida/Sen-Lean4">Sen24</a></h3>
      <p>A staged social-choice research program: audited finite base case, representation-sensitive repair, proof-layer transfer, dimensional boundary, and M3 reportability contracts.</p>
      <p><code>Lean 4</code> <code>SAT/LRAT</code> <code>social choice</code></p>
    </td>
    <td width="33%" valign="top">
      <h3><a href="https://ssrn.com/abstract=6842485">Abstraction Contracts</a></h3>
      <p>AI poker audit research showing that an abstract report can fail to determine original-game exploitability without an explicit abstraction contract.</p>
      <p><code>evaluation claims</code> <code>exploitability</code> <code>reportability</code></p>
    </td>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/SHayashida/TruthWeave">TruthWeave</a></h3>
      <p>Research infrastructure for claim-source bindings, admissibility rules, reviewer packets, provenance gates, and executable verification.</p>
      <p><code>research infrastructure</code> <code>provenance</code> <code>verification</code></p>
    </td>
  </tr>
</table>

## Sen24 Research Program

<p align="center">
  <img src="assets/sen24-roadmap.svg" alt="Sen24 research roadmap from audited base case to governance synthesis" width="100%" />
</p>

Sen24 uses the fixed case of **2 voters and 4 alternatives** as a minimal audited laboratory. The program does not stop at proving an impossibility result. It asks what can be transferred, what changes when the representation changes, which repairs are genuinely invariant, and what an AI-assisted institution would need to report for its conclusions to remain reviewable.

**Program status:** research is complete through **M2.1**. M1 is publicly available on jxiv, and M1.5 was published on SSRN on June 12, 2026. The M2 manuscript has been submitted to SSRN but is not yet public; its SSRN DOI link will be added after publication.

| Milestone | Central question and contribution | Corresponding paper or artifact | Current state |
|---|---|---|---|
| **M1: Audited base case** | Can the SAT/UNSAT frontier be mapped with explicit semantic, encoding, proof, witness, and audit boundaries? Establishes the finite Sen24 laboratory and its audit contract. | [*Mapping the SAT/UNSAT Frontier of Sen's Liberal Paradox at n=2, m=4*](https://doi.org/10.51094/jxiv.3383) | Research complete; preprint published on jxiv |
| **M1.5: Representation-sensitive repair** | Do equivalent encodings yield the same repair explanation? Shows that repair explanations need not be canonical even under clause-equivalent encodings. | [*Repair Explanations are Not Canonical under Clause-Equivalent Encodings*](https://doi.org/10.2139/ssrn.6842738) | Research complete; published on SSRN on June 12, 2026 |
| **M2: Proof-layer transfer** | What transfers from Sen24 to the finite family? Kernel-checks a semantic lift while proving a scope wall: the base-case CNF witness and audit contract do not automatically transfer. | *The Sen Liberal Paradox at Family Scale* ([title and abstract record](https://www.researchgate.net/publication/405985133_The_Sen_Liberal_Paradox_at_Family_Scale_A_Kernel-Checked_Proof-Layer_Lift_Its_WitnessAudit_Boundary_and_a_Transfer_Contract)) · [reproducibility snapshot](https://doi.org/10.5281/zenodo.20468650) | Research complete; submitted to SSRN, not yet public |
| **M2.1: Dimensional sensitivity** | Where does the M1.5 non-canonicity witness survive? It persists when alternatives expand from `(2,4)` to `(2,5)`, while the strong clause-multiset-equivalence shield stops along the voter dimension at `(3,4)`. | [Two-sided M2.1 result note](https://github.com/SHayashida/Sen-Lean4/blob/main/docs/m2_1_status_summary.md) | Research complete; paper not yet public |
| **M3: Reportability contracts** | Under which explicit grouped-invariance and scope conditions can representation-sensitive repair claims become reportable? | *Reportability Contracts for Representation-Sensitive Repair Claims in Social Choice* | Working paper / theorem note in preparation |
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

## Selected Papers

- **Mapping the SAT/UNSAT Frontier of Sen's Liberal Paradox at n=2, m=4: An Auditable Possibility Atlas with Proof- and Witness-Carrying Evidence** (2026)<br>
  Establishes the audited Sen24 base case across 32 axiom configurations, separating semantic proof, CNF audit, UNSAT evidence, and validated SAT witnesses. [jxiv](https://doi.org/10.51094/jxiv.3383)

- **Repair Explanations are Not Canonical under Clause-Equivalent Encodings: Evidence from the Sen24 Base Case** (June 12, 2026)<br>
  Demonstrates that clause-equivalent encodings can support different repair explanations, making the representation contract part of the reportable claim. [SSRN](https://doi.org/10.2139/ssrn.6842738)

- **The Sen Liberal Paradox at Family Scale: A Kernel-Checked Proof-Layer Lift, Its Witness/Audit Boundary, and a Transfer Contract** (2026)<br>
  Separates kernel-checked proof transfer from the additional encoding contract required to transfer a finite CNF witness. Submitted to SSRN; not yet public. [Title and abstract record](https://www.researchgate.net/publication/405985133_The_Sen_Liberal_Paradox_at_Family_Scale_A_Kernel-Checked_Proof-Layer_Lift_Its_WitnessAudit_Boundary_and_a_Transfer_Contract)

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

## Applied Governance Output

[AI Audit Control Matrix](https://github.com/SHayashida/AI-Audit-Control-Matrix) is an applied governance artifact: a bounded auditability architecture for connecting AI governance claims to controls, evidence, test procedures, approval logic, monitoring, retest logic, and assurance limits. It is downstream of the research program rather than the main research identity.

## Research Method

```text
social or governance question
  -> explicit representation and abstraction contract
  -> formal, computational, or evidence-bearing artifact
  -> adversarial review and reproducible checks
  -> bounded conclusion with disclosed limits
```

My responsibility is to formulate the question, define the contract, choose admissible evidence, design independent checks, inspect failure cases, and state the boundary of the claim. The resulting artifacts use **Python, Lean 4, SAT/LRAT verification, structured research pipelines, schemas, CI, and provenance records** where they improve inspectability.

I prefer artifacts that expose their own limits: proof boundaries, negative cases, source requirements, reproducible commands, observability constraints, and assurance ceilings.

I use AI-assisted development extensively to turn research specifications into code, formalizations, tests, and documentation. AI assistance is part of the method, not evidence that a result is correct.

## Collaboration

I am interested in focused research collaborations and advisory work at the intersection of:

- AI-assisted collective and institutional decision-making
- computational social choice and representation-sensitive repair
- evaluations, provenance, and evidence-carrying research
- agentic AI authority, oversight, and auditability architecture
- translation of formal results into technical notes and governance design

For research context and publication identity, see [ResearchGate](https://www.researchgate.net/profile/Shunya-Hayashida), [ORCID](https://orcid.org/0000-0002-5019-3758), [SSRN](https://papers.ssrn.com/sol3/cf_dev/AbsByAuth.cfm?per_id=9824132), and [Zenodo](https://zenodo.org/search?q=metadata.creators.person_or_org.name%3A%22Hayashida%2C%20Shunya%22&l=list&p=1&s=10&sort=bestmatch). For implementation details, start with the repositories above.

<p align="center">
  <sub>Research should not only produce answers. It should make clear what permits those answers to be trusted.</sub>
</p>
