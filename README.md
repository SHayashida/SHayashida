# Shunya Hayashida

<p align="center">
  <img src="assets/header.svg" width="760" alt="Shunya Hayashida, Independent Researcher. Formal Methods for System Assurance." />
</p>

## Research / 研究紹介

**I study the guarantees that verification and evaluation evidence can support when specifications, representations, or abstraction assumptions change.**

My field is **formal methods**, with system and AI assurance as the research objective. I use mathematical proofs, model checking, and controlled computational experiments to determine when a result supports a claim about the original specification, system, or agent. Making those conditions explicit supports technical accountability.

**独立研究者｜システム保証のための形式手法**

仕様や抽象化の前提が変わると、検証や評価の結果から何を保証できるのでしょうか。プログラムの契約修復やゲームにおける戦略評価を対象に、数学的証明・モデル検査・計算実験を用いて、保証が成り立つ条件と必要な証拠を研究しています。

## Selected Papers / 主要論文

### When Verification Passes after Relaxation: Assurance-Aware Recovery of Contract-Based Programs

*Public manuscript · Formal verification and specification repair*

**Question.** When verification passes after a contract is relaxed, which assurance claims survive the repair?

契約を緩めて検証に通ったとき、どの保証が維持されるかを分析します。有限の修復候補に対する定理と、Kaniの検証例でその条件が崩れる事例を示します。

<details>
<summary>Technical result and scope / 技術的成果と適用範囲</summary>

**Result and scope.** Theorem 4.1 characterizes when filtering a finite family of successful edits to its inclusion-minimal members preserves the minimal assurance-label frontier. A pinned upstream Kani harness gives a counterexample under the internal source-contract policy. Under the public source policy, a guard-only repair covers the tested label. The public implementation claim remains unresolved. In the DivRem control, three tested strategies retained the same acceptable repair. The study establishes a distinction between assurance outcomes and leaves practical improvements in repair selection open.

</details>

[Manuscript](https://github.com/SHayashida/assurance-aware-recovery/blob/main/manuscript/paper.pdf) · [Artifact](https://github.com/SHayashida/assurance-aware-recovery) · [Offline reproduction](https://github.com/SHayashida/assurance-aware-recovery/blob/main/manuscript/REPRODUCIBILITY.md) · [Claim–evidence matrix](https://github.com/SHayashida/assurance-aware-recovery/blob/main/manuscript/CLAIM_EVIDENCE_MATRIX.csv)

### Abstraction Contracts and Sharp Bounds on Exploitability

*Working paper v2 · December 2026 · Game abstraction and evaluation*

**Question.** What can an abstract strategy report certify about exploitability in the original game?

抽象化された戦略報告から、元のゲームでの戦略の悪用可能性をどこまで評価できるかを研究します。所定の条件を満たす有限二人零和ゲームで、NashConvの取り得る厳密な範囲を求めます。

<details>
<summary>Technical result and scope / 技術的成果と適用範囲</summary>

**Result and scope.** For an explicitly represented finite two-player zero-sum extensive-form game with perfect recall and rational data, fixing the report, local abstraction maps, and applicable continuation rules defines the compatible strategy lifts. For consistent reports under these constraints, the attainable original-game NashConv values form a sharp interval. A sequence-form linear program computes its lower endpoint in polynomial time. Upper-threshold certification and deciding point identification are coNP-complete in the stated model. Controlled Leduc poker comparisons use frozen reports and rational certificates for the opening-support checks.

</details>

[SSRN record](https://doi.org/10.2139/ssrn.6842485) · [v2 artifact and reproduction](https://github.com/SHayashida/poker-abstraction-nonidentifiability/tree/v2) · [Proofs and model](https://github.com/SHayashida/poker-abstraction-nonidentifiability/blob/v2/papers/exploitability_bounds/core_results.md)

## Current Research Directions

- **Specification semantics and assurance.** How interpretations of natural-language requirements affect what a state-based formal model can verify.
- **Contract-based verification and repair.** Which obligations and client guarantees survive changes to a specification or implementation.
- **Game abstraction and agent evaluation.** What disclosures and evidence let an abstract evaluation support claims about behavior in the original environment.

## Earlier Research

- **SocialChoiceAtlas.** The originating case for my work on reportability, with Lean 4 proofs, SAT/LRAT certificates, and results on representation-sensitive repairs, semantic transfer, and contract-relative reporting. [Sen-Lean4](https://github.com/SHayashida/Sen-Lean4)
- **Dafny Repair Audit.** Controlled caller, callee, and implementation repairs illustrate how verification outcomes depend on the declared client scope. [Finite audit](https://github.com/SHayashida/dafny-m3-repair/blob/main/m3/README.md)

<details>
<summary>Earlier papers and evidence (M1–M3)</summary>

- M1 · Audited finite frontier. [Jxiv](https://doi.org/10.51094/jxiv.3383)
- M1.5 · Non-canonicity under clause-equivalent encodings. [SSRN](https://doi.org/10.2139/ssrn.6842738)
- M2 · Kernel-checked semantic obstruction bridge. [SSRN](https://ssrn.com/abstract=6869000)
- M2.1 · Dimension-sensitive boundary evidence. [Research note](https://github.com/SHayashida/Sen-Lean4/blob/main/docs/m2_1_status_summary.md)
- M3 · Contract-relative reporting of repairs. [SSRN](https://ssrn.com/abstract=7019100)

</details>

## Applied Work

**AI Audit Control Matrix.** An applied governance architecture linking claims to evidence requirements, test procedures, approval conditions, reassessment, and explicit assurance limits for environments with limited observability. [Control matrix and worked example](https://github.com/SHayashida/AI-Audit-Control-Matrix)

## Methods

Formal verification, model checking, theorem proving, SAT/SMT solving, game-theoretic analysis, controlled computational experiments, and reproducible artifact validation. My public artifacts use Lean 4, Dafny, Kani, and Python. I use AI-assisted development in implementation and documentation and link research claims to proofs, experimental outputs, or executable checks.

## Collaboration

I welcome collaborations on specification semantics, verification-guided repair, and evidence requirements for evaluating agents under abstraction.

[ORCID](https://orcid.org/0000-0002-5019-3758) · [SSRN](https://papers.ssrn.com/sol3/cf_dev/AbsByAuth.cfm?per_id=9824132) · [ResearchGate](https://www.researchgate.net/profile/Shunya-Hayashida) · [Zenodo](https://zenodo.org/search?q=metadata.creators.person_or_org.name%3A%22Hayashida%2C%20Shunya%22&l=list&p=1&s=10&sort=bestmatch)
