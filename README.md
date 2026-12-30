# Shunya Hayashida

<p align="center">
  <img src="assets/header.svg" width="760" alt="Shunya Hayashida, Independent Researcher | Formal Methods &amp; AI Assurance" />
</p>

**I study what verification and evaluation evidence can legitimately establish about software and AI systems.**

I combine formal methods and empirical evaluation to investigate how assurance claims depend on specifications, representations, evaluation procedures, and deployment conditions. My goal is to help teams decide when they can rely on an AI system, for which tasks, and on what evidence.

Alongside my independent research, I lead corporate operations at a Japanese technology company. My responsibilities span information security, internal controls, finance, legal operations, and enterprise AI adoption.

**独立研究者｜形式手法とAIアシュアランス**

仕様や抽象化の前提が異なれば、検証や評価の結果から導ける保証も変わります。契約修復やゲームにおける戦略評価を題材に、数学的証明・モデル検査・計算実験を用いて、何をどこまで保証できるのかを研究しています。

## Applied Work / 実務への応用

### [AI Audit Control Matrix](https://github.com/SHayashida/AI-Audit-Control-Matrix) · Enterprise AI assurance

**Can reviewers rule out an AI assistant’s ability to take actions on a user’s behalf?** In a worked example, the specification of a hypothetical employee assistant allows drafting and read-only retrieval. The evidence pack lacks a current record of which tools the assistant can call and which systems it can reach.

The review therefore leaves the action control (IGA-ACT-01) open. Before marking it inapplicable, reviewers must check the deployed configuration against the stated scope. This is one of 24 controls linking evidence and test criteria to decisions about rollout, restrictions, retesting, and recovery under limited logging.

架空の社内生成AIアシスタントを例に、仕様上の想定と証拠から確認できる範囲を区別しています。外部システムへの書き込みなどに関する統制を適用対象外と判断できるかは、実際に有効なツールと接続先の設定を確認するまで結論を保留します。

[Worked example](https://github.com/SHayashida/AI-Audit-Control-Matrix/tree/main/worked-example/internal-genai-assistant) · [Evidence and gaps](https://github.com/SHayashida/AI-Audit-Control-Matrix/blob/main/worked-example/internal-genai-assistant/control_to_evidence_traceability.csv) · [24 controls](https://github.com/SHayashida/AI-Audit-Control-Matrix/blob/main/artifacts/internal_genai_assistant_priority_controls.json) · [日本語版](https://github.com/SHayashida/AI-Audit-Control-Matrix/blob/main/README.ja.md)

## Selected Papers / 主要論文

### When Verification Passes after Relaxation: Assurance-Aware Recovery of Contract-Based Programs

*Public manuscript · Formal verification and specification repair*

**Question.** When verification passes after a contract is relaxed, which assurance claims survive the repair?

契約を緩和して検証が成功した場合に、どの保証が維持されるのかを分析します。有限個の修復候補について、包含極小な修正に絞っても最小保証ラベルの境界が保たれる条件を定理として示し、Kaniを用いた検証例では、その条件が成立しない反例を確認します。

<details>
<summary>Technical result and scope / 技術的成果と適用範囲</summary>

**Result and scope.** Theorem 4.1 characterizes when filtering a finite family of successful edits to its inclusion-minimal members preserves the minimal assurance-label frontier. A pinned upstream Kani harness gives a counterexample under the internal source-contract policy. Under the public source policy, a guard-only repair covers the tested label. The public implementation claim remains unresolved. In the DivRem control, three tested strategies retained the same acceptable repair. The study establishes a distinction between assurance outcomes and leaves practical improvements in repair selection open.

</details>

[Manuscript](https://github.com/SHayashida/assurance-aware-recovery/blob/main/manuscript/paper.pdf) · [Artifact](https://github.com/SHayashida/assurance-aware-recovery) · [Offline reproduction](https://github.com/SHayashida/assurance-aware-recovery/blob/main/manuscript/REPRODUCIBILITY.md) · [Claim–evidence matrix](https://github.com/SHayashida/assurance-aware-recovery/blob/main/manuscript/CLAIM_EVIDENCE_MATRIX.csv)

### Abstraction Contracts and Sharp Bounds on Exploitability

*Working paper v2 · December 2026 · Game abstraction and evaluation*

**Question.** What can an abstract strategy report certify about exploitability in the original game?

抽象化された戦略の報告から、元のゲームにおけるエクスプロイタビリティをどこまで評価できるのかを研究します。完全記憶を持つ有限二人零和展開型ゲームを対象に、NashConvが取り得る値の鋭い範囲を導きます。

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

## Methods

Formal verification, model checking, theorem proving, SAT/SMT solving, game-theoretic analysis, controlled computational experiments, and reproducible artifact validation. My public artifacts use Lean 4, Dafny, Kani, and Python. I use AI-assisted development in implementation and documentation and link research claims to proofs, experimental outputs, or executable checks.

## Collaboration

I welcome collaborations on enterprise AI evaluation and deployment decisions, specification semantics, verification-guided repair, and evidence requirements for evaluating agents under abstraction.

[ORCID](https://orcid.org/0000-0002-5019-3758) · [SSRN](https://papers.ssrn.com/sol3/cf_dev/AbsByAuth.cfm?per_id=9824132) · [ResearchGate](https://www.researchgate.net/profile/Shunya-Hayashida) · [Zenodo](https://zenodo.org/search?q=metadata.creators.person_or_org.name%3A%22Hayashida%2C%20Shunya%22&l=list&p=1&s=10&sort=bestmatch)
