<p align="center">
  <img src="assets/header.svg" alt="Shunya Hayashida | Technical Accountability, AI Assurance, and Formal Verification" width="100%" />
</p>

## Research

**I study what a successful verification result still guarantees after a software contract changes.**

My research in **Technical Accountability and AI Assurance** connects formal verification with the evidence people need to assess a repair. I use program specifications, controlled experiments, and reproducible artifact audits to track which obligations a repair preserves and which conclusions reviewers can draw from the resulting evidence.

## Featured Research

### When Verification Passes after Relaxation: Assurance-Aware Recovery of Contract-Based Programs

Relaxing a contract can make verification pass while changing the obligation being checked. This paper asks when an inclusion-minimal repair in a local verification scope preserves the information needed to assess assurance under a declared policy.

A pinned upstream **Kani** harness provides a counterexample under the internal source-contract policy. Under the public source policy, a guard-only repair covers the target label in that same harness. A separate DivRem control records agreement across three repair selection strategies. The artifact documents the conditions for each result and records the public implementation claim as unresolved.

[Read the manuscript](https://github.com/SHayashida/assurance-aware-recovery/blob/main/manuscript/paper.pdf) · [Explore the companion artifact](https://github.com/SHayashida/assurance-aware-recovery) · [Reproduce the evidence](https://github.com/SHayashida/assurance-aware-recovery/blob/main/manuscript/REPRODUCIBILITY.md) · [Inspect the claim–evidence matrix](https://github.com/SHayashida/assurance-aware-recovery/blob/main/manuscript/CLAIM_EVIDENCE_MATRIX.csv)

The archived evidence can be checked offline with Python, without installing Kani. The checker reads the raw logs, recomputes the counterexample certificate, and checks the recorded control results.

## Methods in Practice

| Capability | Research evidence |
| --- | --- |
| **Model checking and reproducible experiments** | Kani harness replay, finite and SMT models, and Python checks that recompute results from archived evidence. [Assurance-Aware Recovery](https://github.com/SHayashida/assurance-aware-recovery) |
| **Contract-based program verification** | Dafny experiments compare caller, callee, and implementation repairs. In one finite example, strengthening a caller precondition passes locally but breaks compatibility when an existing upstream client enters the verification scope. [Dafny Repair Audit](https://github.com/SHayashida/dafny-m3-repair/blob/main/m3/README.md) |
| **Mechanized proofs and certificates** | Lean 4 and SAT/LRAT artifacts track the scope of formal proofs, computational certificates, and checked witnesses. [Sen-Lean4](https://github.com/SHayashida/Sen-Lean4) |

## Related Work

- **Evaluation assurance.** An AI poker study shows how the same abstract strategy report can imply different original-game exploitability values under different lifting rules. [Abstraction Contracts](https://ssrn.com/abstract=6842485)
- **Applied AI governance.** A control matrix connects governance claims to evidence requirements, test procedures, approval, and reassessment. [AI Audit Control Matrix](https://github.com/SHayashida/AI-Audit-Control-Matrix)
- **Research infrastructure.** A separate project develops claim-to-source bindings, provenance checks, and reviewer packets. [TruthWeave](https://github.com/SHayashida/TruthWeave)

<details>
<summary>Research origins and earlier papers (M1–M3)</summary>

Sen24 was the originating case for my work on reportability. The sequence began with an audited finite witness, exposed how equivalent encodings can yield different repairs, and developed conditions for reporting repairs under explicit contracts. The featured manuscript brings these questions into contract-based software verification.

- **M1.** Audited SAT/UNSAT frontier and checked witnesses. [Jxiv preprint](https://doi.org/10.51094/jxiv.3383)
- **M1.5.** Non-canonicity of repair explanations under clause-equivalent encodings. [SSRN preprint](https://doi.org/10.2139/ssrn.6842738)
- **M2.** Kernel-checked semantic transfer and the limits of transferring base-case artifacts. [SSRN preprint](https://ssrn.com/abstract=6869000)
- **M2.1.** Dimension-sensitive boundaries of the non-canonicity result. [Research note](https://github.com/SHayashida/Sen-Lean4/blob/main/docs/m2_1_status_summary.md)
- **M3.** Contract-relative reporting of repair explanations. [SSRN preprint](https://ssrn.com/abstract=7019100)

</details>

## Collaboration

I welcome research collaborations on verification-guided repair, evaluation evidence, and technical accountability for AI systems. I use AI-assisted development for implementation and documentation, and substantiate research claims with proofs, measured results, and reproducible checks.

[ORCID](https://orcid.org/0000-0002-5019-3758) · [SSRN](https://papers.ssrn.com/sol3/cf_dev/AbsByAuth.cfm?per_id=9824132) · [ResearchGate](https://www.researchgate.net/profile/Shunya-Hayashida) · [Zenodo](https://zenodo.org/search?q=metadata.creators.person_or_org.name%3A%22Hayashida%2C%20Shunya%22)
