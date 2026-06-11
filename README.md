<p align="center">
  <img src="assets/header.svg" alt="Shunya Hayashida - Independent Researcher in AI Governance and Computational Social Choice" width="100%" />
</p>

<p align="center">
  <a href="https://orcid.org/0000-0002-5019-3758"><img src="https://img.shields.io/badge/ORCID-0000--0002--5019--3758-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID" /></a>
  <a href="https://www.researchgate.net/profile/Shunya-Hayashida"><img src="https://img.shields.io/badge/ResearchGate-Profile-00CCBB?style=flat-square&logo=researchgate&logoColor=white" alt="ResearchGate profile" /></a>
  <a href="https://papers.ssrn.com/sol3/cf_dev/AbsByAuth.cfm?per_id=9824132"><img src="https://img.shields.io/badge/SSRN-Author_Page-154881?style=flat-square" alt="SSRN author page" /></a>
  <a href="https://zenodo.org/search?q=metadata.creators.person_or_org.name%3A%22Hayashida%2C%20Shunya%22&l=list&p=1&s=10&sort=bestmatch"><img src="https://img.shields.io/badge/Zenodo-Research_Records-1682D4?style=flat-square&logo=zenodo&logoColor=white" alt="Zenodo research records" /></a>
  <a href="https://github.com/SHayashida?tab=repositories"><img src="https://img.shields.io/badge/Open_Source-Research_Artifacts-181717?style=flat-square&logo=github" alt="Open-source research artifacts" /></a>
</p>

## Research Focus

I am an independent researcher studying **abstraction contracts for AI-assisted social decision-making**: how collective decision procedures can remain inspectable, contestable, and auditable when AI systems participate in institutional reasoning.

My work connects computational social choice, formal verification, auditable research systems, and AI governance. The unifying question is:

> What must remain explicit when a complex social decision is converted into data, a model, a report, or an automated action?

I use **abstraction contract** to describe the missing layer between a simplified representation and a reportable conclusion: what was preserved, what was omitted, how observations were produced, which value judgments entered the process, what evidence supports the result, and where the conclusion stops.

## Why This Matters

AI systems increasingly help rank options, allocate attention and resources, propose institutional rules, summarize evidence, and act under delegated authority. In these settings, a technically valid output can still support an invalid social claim.

The failure often occurs outside the model itself:

- two systems can produce the same abstract report while implying different real-world conclusions;
- logically equivalent encodings can produce different explanations of what should be repaired;
- an apparently neutral repair can conceal a choice about rights, welfare, representation, or admissible evidence;
- a model with acceptable technical properties can become high-risk when connected to tools, data, or re-delegation pathways.

**So what?** Governance cannot stop at model cards, principles, or output explanations. Decision systems need explicit contracts connecting representations to claims, claims to evidence, and delegated authority to reviewable controls. My research develops the formal arguments and public artifacts needed to make those connections inspectable.

## Research Program

| | Research direction | Core question |
|---|---|---|
| **01** | **Computational social choice foundations** | What structural limits arise when individual rights, preferences, and collective decisions must coexist? |
| **02** | **Abstraction contracts and repair** | Which conclusions survive changes in representation, and where do hidden value judgments enter an explanation or repair? |
| **03** | **Auditable AI-assisted research** | What must be recorded so that AI-supported claims can be inspected, replayed, and challenged? |
| **04** | **Authority-based AI governance** | How should execution authority, system connections, re-delegation, evidence, and assurance limits be governed? |

## Selected Work

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/SHayashida/Sen-Lean4">Sen24 Research Program</a></h3>
      <p>A staged research program moving from an auditable finite base case to representation-sensitive repair, family-scale transfer, positive theory, and governance synthesis.</p>
      <p><code>Lean 4</code> <code>SAT/LRAT</code> <code>computational social choice</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/SHayashida/TruthWeave">TruthWeave</a></h3>
      <p>An auditable research production system that binds claims to admissible sources, evidence, reviewer packets, and executable verification.</p>
      <p><code>Python</code> <code>provenance</code> <code>reproducibility</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/SHayashida/AI-Audit-Control-Matrix">AI Audit Control Matrix</a></h3>
      <p>A bounded auditability architecture connecting governance claims to controls, evidence, test procedures, approval logic, and assurance limits.</p>
      <p><code>AI governance</code> <code>controls</code> <code>assurance</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/SHayashida/AI-Auditability-Architect">AI Auditability Architect</a></h3>
      <p>A research and implementation workspace for turning governance claims into testable controls, evidence packs, implementation profiles, and explicit assurance boundaries.</p>
      <p><code>evidence architecture</code> <code>governance</code> <code>auditability</code></p>
    </td>
  </tr>
</table>

## Sen24 Research Program

<p align="center">
  <img src="assets/sen24-roadmap.svg" alt="Sen24 research roadmap from audited base case to governance synthesis" width="100%" />
</p>

Sen24 uses the fixed case of **2 voters and 4 alternatives** as a minimal audited laboratory. The program does not stop at proving an impossibility result. It asks what can be transferred, what changes when the representation changes, which repairs are genuinely invariant, and what an AI-assisted institution would need to report for its conclusions to remain reviewable.

**Program status:** research is complete through **M2.1**. M1 is publicly available on jxiv; the M1.5 and M2 manuscripts have been submitted to SSRN but are not yet public. Their SSRN DOI links will be added after publication.

| Milestone | Central question and contribution | Corresponding paper or artifact | Current state |
|---|---|---|---|
| **M1: Audited base case** | Can the SAT/UNSAT frontier be mapped with explicit semantic, encoding, proof, witness, and audit boundaries? Establishes the finite Sen24 laboratory and its audit contract. | [*Mapping the SAT/UNSAT Frontier of Sen's Liberal Paradox at n=2, m=4*](https://doi.org/10.51094/jxiv.3383) | Research complete; preprint published on jxiv |
| **M1.5: Representation-sensitive repair** | Do equivalent encodings yield the same repair explanation? Shows that repair explanations need not be canonical even under clause-equivalent encodings. | *Repair Explanations Are Not Canonical under Clause-Equivalent Encodings* ([title and abstract record](https://www.researchgate.net/publication/403714302_Repair_Explanations_Are_Not_Canonical_under_Clause-Equivalent_Encodings_Evidence_from_the_Sen24_Base_Case)) | Research complete; submitted to SSRN, not yet public |
| **M2: Proof-layer transfer** | What transfers from Sen24 to the finite family? Kernel-checks a semantic lift while proving a scope wall: the base-case CNF witness and audit contract do not automatically transfer. | *The Sen Liberal Paradox at Family Scale* ([title and abstract record](https://www.researchgate.net/publication/405985133_The_Sen_Liberal_Paradox_at_Family_Scale_A_Kernel-Checked_Proof-Layer_Lift_Its_WitnessAudit_Boundary_and_a_Transfer_Contract)) · [reproducibility snapshot](https://doi.org/10.5281/zenodo.20468650) | Research complete; submitted to SSRN, not yet public |
| **M2.1: Dimensional sensitivity** | Where does the M1.5 non-canonicity witness survive? It persists when alternatives expand from `(2,4)` to `(2,5)`, while the strong clause-multiset-equivalence shield stops along the voter dimension at `(3,4)`. | [Two-sided M2.1 result note](https://github.com/SHayashida/Sen-Lean4/blob/main/docs/m2_1_status_summary.md) | Research complete; paper not yet public |
| **M3: Positive theory** | Under which explicit grouped-invariance conditions can liberal-origin structure become representation-robust, and how does this connect to Arrow-type settings? | Working paper planned; title and claim boundary not yet frozen | Planned theorem and paper |
| **M4: Governance synthesis** | Under which delegation and abstraction contracts is auditability preserved when AI systems participate in institutional decisions? Connects the formal program to AI governance. | Synthesis paper planned; title and claim boundary not yet frozen | Planned theorem and paper |

The research arc is:

```text
audited finite base case
  -> negative discovery: repair depends on representation
  -> transfer map: what lifts and where the witness boundary stops
  -> positive theory: conditions for representation-robust conclusions
  -> governance synthesis: preserving auditability under AI-assisted delegation
```

This structure separates two questions that are often conflated: **what a formal result proves**, and **what evidence permits that result, explanation, or repair to be reported outside its original representation**.

## From Projects to Contribution

| Project | What it investigates | Why it matters beyond the project |
|---|---|---|
| **Sen base case** | Kernel-checked impossibility, witness boundaries, and representation-sensitive repair | Formal verification can establish a theorem without making every explanation or policy repair canonical. |
| **Abstraction contracts** | Whether a report determines the underlying exploitability or decision claim | Evaluation results need a declared mapping from the abstraction back to the system being judged. |
| **TruthWeave** | Claim-source bindings, admissibility rules, reviewer packets, and executable verification | AI-assisted research needs an audit spine, not only fluent text or a reproducible environment. |
| **AI Auditability Architect** | Controls, evidence hierarchies, observability profiles, and assurance ceilings | Governance claims become useful only when a reviewer can identify what to test and what remains unknown. |
| **Authority-based governance** | Delegated execution, connected systems, re-delegation, and impact scope | Agentic risk depends on what a system is permitted and able to do, not only on the model in isolation. |

## Selected Research

- **Mapping the SAT/UNSAT Frontier of Sen's Liberal Paradox at n=2, m=4: An Auditable Possibility Atlas with Proof- and Witness-Carrying Evidence** (2026)<br>
  Establishes the audited Sen24 base case across 32 axiom configurations, separating semantic proof, CNF audit, UNSAT evidence, and validated SAT witnesses. [jxiv](https://doi.org/10.51094/jxiv.3383)

- **The Sen Liberal Paradox at Family Scale: A Kernel-Checked Proof-Layer Lift, Its Witness/Audit Boundary, and a Transfer Contract** (2026)<br>
  Separates kernel-checked proof transfer from the additional encoding contract required to transfer a finite CNF witness. Submitted to SSRN; not yet public. [Title and abstract record](https://www.researchgate.net/publication/405985133_The_Sen_Liberal_Paradox_at_Family_Scale_A_Kernel-Checked_Proof-Layer_Lift_Its_WitnessAudit_Boundary_and_a_Transfer_Contract)

- **Abstraction Contracts and Report-Level Non-Determinacy of Exploitability Claims** (2026)<br>
  Shows why an abstract report alone does not determine original-game exploitability and specifies the contract needed for an auditable claim. [Title and abstract record](https://www.researchgate.net/publication/405980299_Abstraction_Contracts_and_Report-Level_Non-Determinacy_of_Exploitability_Claims)

- **自律遂行型 AI のシステミックリスクに対する権限制御型ガバナンス - モデル規制の補完としての権限構成単位アプローチ** (2026)<br>
  Proposes the authority-configuration unit as a governance object for delegated execution, system connections, re-delegation, and impact scope. [Title and abstract record](https://www.researchgate.net/publication/403772277_zilusuixingxing_AI_noshisutemikkurisukuniduisuruquanxianzhiyuxinggabanansu-moderuguizhinobuwantoshitenoquanxiangouchengdanweiapurochi)

- **Repair Explanations Are Not Canonical under Clause-Equivalent Encodings: Evidence from the Sen24 Base Case** (2026)<br>
  Demonstrates that clause-equivalent encodings can support different repair explanations, making the representation contract part of the reportable claim. Submitted to SSRN; not yet public. [Title and abstract record](https://www.researchgate.net/publication/403714302_Repair_Explanations_Are_Not_Canonical_under_Clause-Equivalent_Encodings_Evidence_from_the_Sen24_Base_Case)

- **Making the Host Rule Explicit in Monty Hall-Type Problems: A Pedagogical Note** (2026)<br>
  Models the host protocol explicitly to distinguish probabilistic problems that share a verbal surface form but imply different posteriors. [SSRN](https://doi.org/10.2139/ssrn.6463484)

Complete publication records: [ResearchGate](https://www.researchgate.net/profile/Shunya-Hayashida) / [ORCID](https://orcid.org/0000-0002-5019-3758) / [SSRN](https://papers.ssrn.com/sol3/cf_dev/AbsByAuth.cfm?per_id=9824132) / [Zenodo](https://zenodo.org/search?q=metadata.creators.person_or_org.name%3A%22Hayashida%2C%20Shunya%22&l=list&p=1&s=10&sort=bestmatch)

## Research Method

```text
social or governance question
  -> explicit representation and abstraction contract
  -> formal, computational, or evidence-bearing artifact
  -> adversarial review and reproducible checks
  -> bounded conclusion with disclosed limits
```

I use AI-assisted development extensively to turn research specifications into code, formalizations, tests, and documentation. AI assistance is part of the method, not evidence that a result is correct.

My responsibility is to formulate the question, define the contract, choose admissible evidence, design independent checks, inspect failure cases, and state the boundary of the claim. The resulting artifacts use **Python, Lean 4, SAT/LRAT verification, structured research pipelines, schemas, CI, and provenance records** where they improve inspectability.

I prefer artifacts that expose their own limits: proof boundaries, negative cases, source requirements, reproducible commands, observability constraints, and assurance ceilings.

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
