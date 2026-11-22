### ZhenQiang Zhang

Python engineer focused on **LLM agents for science** — tool calling, retrieval, and evaluation. I like systems where the model has to operate real tools and the output can be checked against data, not just sound plausible.

Open to AI / LLM application roles (agents · RAG · evaluation).

---

### Featured

**[VSAgent](https://github.com/zhenqiangZ/VSAgent)** · Python, actively developed
A virtual-screening agent that runs in the terminal. Given a target, it plans the run, prepares receptors and ligands, docks, scores, and streams its tool calls and reasoning live. The output is a set of testable claims — hypothesis, mechanism, evidence, how to verify — not just a ranked list of molecules.

`Python 3.12` `Textual` `50+ tool integrations` `local hybrid retrieval` `read-only web view`

**[Discrete Stapled Peptide Design](https://github.com/zhenqiangZ/discrete_staple)** · Python
Masked discrete diffusion for designing stapled peptides from known antimicrobial peptides. A 24-token residue vocabulary, a conditioned Transformer with cross-attention, pretraining on ~199k paired sequences, then GRPO fine-tuning against an LLM-judge ensemble and property classifiers.

`PyTorch` `discrete diffusion` `GRPO` `LLM-as-judge` `parent-sequence splits`

**[tinySTL](https://github.com/zhenqiangZ/tinySTL)** · C++
A from-scratch STL implementation — allocator, iterator traits, type traits, deque — written to understand how the standard library actually works.

---

### Open source

- [deepset-ai/haystack #13758](https://github.com/deepset-ai/haystack/pull/13758) — **merged**: `ContextRelevanceEvaluator` now handles non-list `relevant_statements`, with regression tests and a release note.
- [getzep/graphiti #2183](https://github.com/getzep/graphiti/pull/2183) — open: restores orphaned database test files and runs them in CI.

---

### Tools I reach for

Python · PyTorch · OpenAI-compatible APIs · tool calling · RAG · Textual · pytest · GitHub Actions · Docker · enough C++ and Rust to read them

---

中文：专注科学领域的 LLM Agent、检索与评测，正在寻找 AI / LLM 应用方向的机会。