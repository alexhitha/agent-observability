---
title: AgentDebug
parent: Papers
nav_order: 15
---

# Where LLM Agents Fail and How They Can Learn from Failures (AgentDebug)
{: .no_toc }

- **Authors:** Kunlun Zhu, Zijia Liu, Bingxuan Li, Muxin Tian, Yingxuan Yang, Jiaxun Zhang, et al. (UIUC, Stanford University, AMD, OpenManus)
- **Venue / Year:** arXiv, 2025 (*preprint*)
- **Link:** [arXiv 2509.25370](https://arxiv.org/abs/2509.25370)
- **Status:** Read
- **Themes:** [Problem formulation and failure taxonomies](../themes.html#problem-formulation-and-failure-taxonomies) · [Failure attribution methods](../themes.html#failure-attribution-methods)

> **Key takeaway.** A single early error cascades through later steps; locating it and providing targeted feedback enables recovery.

1. TOC
{:toc}

---

## Summary

### Problem
How can the root-cause error in a single agent's trajectory be identified, and can the agent recover once it is identified?

### Approach
AgentErrorTaxonomy (memory, reflection, planning, action, system) and AgentErrorBench (200 annotated failures from ALFWorld, WebShop, and GAIA). The AgentDebug method substitutes a corrected action at each step and re-executes; the earliest correction that succeeds is designated the root cause, after which the agent receives targeted feedback and retries.

### Key results
- Step accuracy 45% vs. 28% for the strongest baseline; all-correct accuracy 24.3% vs. 0.3%.
- Household task success after up to five feedback rounds: GPT-4o-mini 21→55%, Qwen3-8B 48→74%, Qwen3-80B 60→84%, at the same token budget as the baselines; smaller models benefit most.
- Exhaustive correction of every step succeeds in only 12% of cases, indicating that LLM-proposed corrections are often not genuine fixes.
- **Profile:** Known failure: yes · Re-runs: yes · Full trace: yes · Production: no

---

## Critical reflection

### Problem addressed
It links fault localization directly to repair.

### Strengths
- Figure 1 illustrates the fault → error → failure chain clearly: a missing interface element yields empty flight and hotel results and ultimately a failed booking; the hotel error is a symptom.
- Feedback yields the largest gains for smaller models.

### Limitations
- Inter-annotator agreement is low (κ = 0.55); memory and planning errors are difficult to distinguish from logs.
- Internal inconsistencies: the text reports that failures cluster at steps 6–15, whereas Figure 3 places 108 of 199 within steps 1–5; Table 1 and the findings section report different figures.
- Results depend heavily on GPT-4.1; other models reach 4–16%.

### Opportunities for improvement
- Production applicability: a 30-step trajectory may require roughly 30 re-executions plus 5 feedback rounds, success must be verified against an answer key, and re-execution is unsafe when actions have side effects.
- Evaluation is limited to three benchmarks and excludes safety-critical domains.

### Methodology
A recipe shared by several papers: run agents on benchmarks, collect 500+ failures, derive a taxonomy with human annotators, label 200 cases as ground truth, and evaluate an LLM-based method against it.

### Practitioner perspective
In its current form the method is too costly and unsafe for production use. The cascade model is nevertheless sound: the most visible error is usually downstream of the originating one.

### Relation to other work
- [MAST](mast.html): team-level rather than single-agent failures.
- [AgenTracer](agentracer.html): trains a dedicated model, which this paper considers too costly.
- [DoVer](dover.html): the other intervention-based method.

---

**Cite as:** Zhu, K., Liu, Z., Li, B., et al. (2025). Where LLM agents fail and how they can learn from failures. *arXiv:2509.25370*.
