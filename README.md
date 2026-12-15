<div align="center">

<img src="assets/profile-banner.svg" alt="ZhenQiang Zhang — AI for Scientific Discovery" width="100%">

**AI Researcher · Python Engineer · Scientific AI**

Building AI systems that turn scientific questions into traceable computational workflows.

[Projects](#featured-projects) · [Open Source](#open-source-contributions) · [Research Interests](#research-interests)

</div>

## About

I'm an AI algorithm research master's student and Python engineer interested in the intersection of **LLM agents, machine learning and computational biology**.

My work focuses on building practical systems for scientific discovery: connecting language models with domain tools, making computational decisions inspectable, and evaluating whether AI-generated results are supported by evidence.

- **Build:** agentic scientific software, tool orchestration, retrieval and evaluation pipelines.
- **Explore:** virtual screening, structure-informed molecular design, peptide and antibody engineering.
- **Value:** reproducibility, explicit uncertainty, measurable evaluation and outputs that can be independently checked.

I'm open to opportunities and collaborations in **AI/LLM engineering, research engineering and scientific AI**.

## Featured Projects

### [VSAgent](https://github.com/zhenqiangZ/VSAgent) · Agentic virtual screening

An agentic framework for **hypothesis-orchestrated virtual screening**. Rather than treating screening as a fixed sequence of docking and ranking steps, VSAgent is designed to help investigate which library, method and execution strategy should be tested given the available evidence.

- Multi-agent orchestration across structure discovery, pocket analysis, ligand analysis, screening, evaluation and affinity workflows.
- Traceable computational artifacts and evidence-aware result assessment.
- Interaction analysis and cross-computation comparison to support testable binding-mode and SAR hypotheses.
- Python 3.12 · Textual · scientific tool integrations · local retrieval.

*Research software under active development. Task-level hit-discovery benchmarks and prospective experimental validation remain important evaluation goals.*

### [Discrete Stapled Peptide Design](https://github.com/zhenqiangZ/discrete_staple) · Generative molecular design

A computational project for designing stapled-peptide candidates from known antimicrobial peptide (AMP) parent sequences.

- Conditional masked discrete-diffusion formulation for identity, single-staple and double-staple designs.
- Transformer-based supervised pretraining with a 24-token residue vocabulary.
- GRPO fine-tuning with multi-objective reward signals and optional reward modelling.
- Parent-sequence-aware held-out evaluation against a random-design baseline.

*The project focuses on computational design and evaluation; predicted candidates require experimental validation.*

### [tinySTL](https://github.com/zhenqiangZ/tinySTL) · C++

A from-scratch implementation of selected C++ Standard Template Library components, including allocators, iterator traits, type traits and deque. Built to understand the abstractions and implementation details behind the standard library.

## Open Source Contributions

- [deepset-ai/haystack #13993](https://github.com/deepset-ai/haystack/pull/13993) — **Merged** · Added opt-in bounded concurrency to `LLMEvaluator.run_async`.
- [deepset-ai/haystack #13758](https://github.com/deepset-ai/haystack/pull/13758) — **Merged** · Hardened `ContextRelevanceEvaluator` against malformed non-list output, with regression coverage.
- [getzep/graphiti #2183](https://github.com/getzep/graphiti/pull/2183) — **Open** · Restored orphaned database test files and added them to CI.

## Research Interests

- Agentic systems for scientific discovery and hypothesis-driven virtual screening.
- Machine learning for peptide and antibody sequence design.
- Structure-aware molecular modelling, interaction analysis and structure–activity relationships.
- Evidence-aware evaluation, data-centric learning and reproducible scientific workflows.

## Tools & Technologies

**Languages:** Python · C++ · Rust

**AI / ML:** PyTorch · Transformer models · LLM APIs · tool calling · GRPO · model evaluation

**Scientific computing:** RDKit · molecular docking workflows · structure analysis · sequence modelling

**Engineering:** RAG · GitHub Actions · testing · CLI applications · reproducible pipelines

---

<div align="center">

**Build useful systems. Test scientific hypotheses. Make results reproducible.**

<sub>中文简介：AI 算法研究硕士生 / Python 工程实践者，关注科学领域 LLM Agent、虚拟筛选、计算分子设计与可验证的机器学习工作流。</sub>

</div>
