---
title: Trajectory Analysis Survey
parent: Papers
nav_order: 10
---

# A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement
{: .no_toc }

- **Authors:** Junjie Wang, Yawen Wang, Mengzhuo Chen, Xiaofei Xie, Chunyang Chen, Fangwen Mu, Zhe Liu, Qing Wang
- **Venue / Year:** IEEE Transactions on Software Engineering, 2026
- **Link:** [DOI](https://doi.org/10.1109/TSE.2026.3717765)
- **Status:** Read
- **Themes:** [Surveys](../themes.html#surveys)

> **Key takeaway.** Agent trajectories are harder to debug than conventional program executions, step-level attribution remains weak, and the authors call for software engineering expertise in fault localization.

1. TOC
{:toc}

---

## Summary

### Problem
How can the execution trajectories of LLM agents be analyzed to attribute failures and improve agent behavior?

### Approach
A structured review of 55 papers published between early 2025 and April 2026, organized along five dimensions: failure taxonomy, failure attribution, system enhancement, monitoring tools, and datasets and benchmarks. Attribution methods are grouped into four families: pattern analysis, LLM reasoning, model fine-tuning, and dynamic runtime methods.

### Key results
- 55 papers reviewed across 5 dimensions.
- 4 families of attribution methods identified.
- Step-level attribution accuracy remains limited across the literature.
- Benchmarks are too similar to one another, and the field is shifting toward full observability (complete traces).

---

## Critical reflection

### Problem addressed
The survey consolidates a rapidly growing and fragmented literature into a single taxonomy, which makes methods with very different mechanisms comparable.

### Strengths
- The four-family classification provides a useful comparative frame; this site adopts it.
- It articulates clearly why agents resist conventional debugging: executions are not repeatable, logs are natural-language conversations, breakpoints and deterministic replay are often unavailable, and errors propagate silently.
- It explicitly invites software engineering researchers to contribute fault-localization expertise.

### Limitations
- *To be added.*

### Opportunities for improvement
- *To be added.*

### Methodology
A literature review organized by analytic dimension rather than by individual paper.

### Practitioner perspective
Each obstacle the authors list (non-repeatable executions, errors that surface far from their origin) also characterizes large distributed systems. The principal difference is that agent logs are prose rather than structured events or stack traces.

### Relation to other work
- [AgentOps Survey](agentops-survey.html): the same domain viewed from operations practice.
- [CHIEF](chief.html) and [TraceElephant](traceelephant.html): from the same research group.

---

**Cite as:** Wang, J., Wang, Y., Chen, M., et al. (2026). A survey for LLM agent trajectory analysis: From failure attribution to enhancement. *IEEE Transactions on Software Engineering*. https://doi.org/10.1109/TSE.2026.3717765
