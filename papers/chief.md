---
title: CHIEF
parent: Papers
nav_order: 17
---

# From Flat Logs to Causal Graphs: Hierarchical Failure Attribution for LLM-based Multi-Agent Systems (CHIEF)
{: .no_toc }

- **Authors:** Yawen Wang, Wenjie Wu, Junjie Wang, Qing Wang
- **Venue / Year:** arXiv, 2026 (*preprint*)
- **Link:** [arXiv 2602.23701](https://arxiv.org/abs/2602.23701)
- **Status:** Read
- **Themes:** [Failure attribution methods](../themes.html#failure-attribution-methods)

> **Key takeaway.** Reconstructing the log as a causal graph allows the root cause to be separated from propagated symptoms.

1. TOC
{:toc}

---

## Summary

### Problem
Reading a long log sequentially conflates root causes with errors that merely propagate from them.

### Approach
Three stages: (1) construct a hierarchical causal graph of subtasks and data dependencies; (2) search it top-down, checking each subtask against LLM-synthesized "virtual oracles"; (3) apply counterfactual screening, four yes/no checks (were the inputs sound? is there a loop? did bad data arrive from upstream? was it corrected later?), to distinguish the root cause from propagated symptoms.

### Key results
- Who&When, algorithm-generated subset: 76.8% agent and 52.0% step accuracy with ground truth, about twice the best original Who&When method in that setting (27%); 45.6% step accuracy without ground truth.
- Hand-crafted subset: 77.6% agent and 29.3% step accuracy; FAMAS remains stronger at the step level (41.4%).
- No re-execution and no training.
- **Profile:** Known failure: yes · Re-runs: no · Full trace: yes · Production: no

---

## Critical reflection

### Problem addressed
It achieves the strongest reported accuracy without re-execution or training, and it explicitly separates cause from symptom.

### Strengths
- The distinction between root cause and propagated symptom is central to diagnosis.
- Performance degrades only modestly without the ground-truth answer, which production settings rarely provide.

### Limitations
- An LLM both writes the checklist and evaluates against it, which raises the test oracle problem: who verifies the verifier?
- Retrieval examples are drawn from GAIA and AssistantBench, the same sources as Who&When, which may act as data leakage and overstate performance on unseen tasks.
- Reasoning remains textual, without proof by execution.

### Opportunities for improvement
- Production systems could supply reviewed plans or rules before deployment, analogous to a design review, yielding a trustworthy checklist. This suits short structured workflows but is harder for open-ended agents, and plans become stale.

### Methodology
Structure first (the graph), then search, then counterfactual verification. Table 1 compares all four families on Who&When and is a useful reference.

### Practitioner perspective
Engineers debug with an implicit dependency model of the system. Making that model explicit is the right step. Frameworks that already represent workflows as graphs could provide this structure directly rather than having an LLM infer it.

### Relation to other work
- [Who&When](who-and-when.html): the benchmark.
- [FAMAS](famas.html): 6–8× higher token cost.
- [AgentRx](agentrx.html): also checks whether an apparent violation was later corrected.

---

**Cite as:** Wang, Y., Wu, W., Wang, J., & Wang, Q. (2026). From flat logs to causal graphs: Hierarchical failure attribution for LLM-based multi-agent systems. *arXiv:2602.23701*.
