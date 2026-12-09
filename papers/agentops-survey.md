---
title: AgentOps Survey
parent: Papers
nav_order: 11
---

# A Survey on AgentOps: Categorization, Challenges, and Future Directions
{: .no_toc }

- **Authors:** Zexin Wang, Jingjing Li, Quan Zhou, Haotian Si, Yuanhao Liu, Jianhui Li, Gaogang Xie, Fei Sun, Dan Pei, Changhua Pei
- **Venue / Year:** arXiv, 2025 (*preprint*)
- **Link:** [arXiv 2508.02121](https://arxiv.org/abs/2508.02121)
- **Status:** Read
- **Themes:** [Surveys](../themes.html#surveys)

> **Key takeaway.** Agent systems require the same operational discipline as other production systems (monitoring, detection, root cause analysis, and resolution), and premature attribution to the model should be avoided.

1. TOC
{:toc}

---

## Summary

### Problem
What does operations practice (AIOps) look like when the system under operation is an LLM agent?

### Approach
A four-stage AgentOps framework: monitoring, anomaly detection, root cause analysis, and resolution. Anomalies are classified as intra-agent (reasoning, planning, action, memory) or inter-agent (communication, trust, termination). Root causes are associated with the owning function: system, model, or orchestration.

### Key results
- A survey without original experiments.

---

## Critical reflection

### Problem addressed
It provides the most explicit bridge between established operations practice and agent systems.

### Strengths
- Root causes are tied to organizational ownership: system (SRE/DevOps), model (ML engineering), and orchestration (agent developers: prompts, plans, rules), the last of which the authors identify as least understood.
- It warns that agent monitoring data may be unreliable because an LLM produced part of it; attribution based on such data risks blaming a step for a claim that was never true, which argues for corroboration from an independent source.
- It cautions that a symptom rarely has a single root cause and that attribution to the model should not be premature.
- It proposes agent-specific metrics such as tokens, cost, and steps per task.

### Limitations
- As a preprint survey without experiments, its contribution is conceptual.

### Opportunities for improvement
- Empirical validation of the four-stage framework on deployed agent systems.

### Methodology
The authors adapt the structure of AIOps for microservices and map agent-specific phenomena onto it.

### Practitioner perspective
The four stages correspond closely to how production incidents are handled in practice. The paper's auction example, in which a bid escalates from 125 to 10,000, illustrates that simple guards (here, a maximum-bid limit) prevent many failures before diagnosis is needed. A task that completed is not necessarily a task that completed correctly, and a fault may exist in the design before the first execution, with runtime traces revealing only its effects.

### Relation to other work
- [AgentDebug](agentdebug.html): intra-agent errors in detail.
- [MAST](mast.html): inter-agent failures in detail.
- [DoVer](dover.html): checkpointing and rollback; also argues that single-step attribution is often ill-posed.

---

**Cite as:** Wang, Z., Li, J., Zhou, Q., et al. (2025). A survey on AgentOps: Categorization, challenges, and future directions. *arXiv:2508.02121*.
