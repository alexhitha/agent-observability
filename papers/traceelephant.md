---
title: TraceElephant
parent: Papers
nav_order: 21
---

# Seeing the Whole Elephant: A Benchmark for Failure Attribution in LLM-based Multi-Agent Systems (TraceElephant)
{: .no_toc }

- **Authors:** Mengzhuo Chen, Junjie Wang, Fangwen Mu, Yawen Wang, Zhe Liu, Huanxiang Feng, Qing Wang
- **Venue / Year:** ACL 2026 (Long Papers)
- **Link:** [ACL Anthology](https://aclanthology.org/2026.acl-long.912/) · [arXiv 2604.22708](https://arxiv.org/abs/2604.22708)
- **Status:** Read
- **Themes:** [Observability and evidence](../themes.html#observability-and-evidence)

> **Key takeaway.** What is not recorded cannot be diagnosed: full execution traces nearly double step-level attribution accuracy.

1. TOC
{:toc}

---

## Summary

### Problem
Who&When logs record only agent outputs, whereas developers debug with full traces: inputs, prompts, tool calls, and environment state.

### Approach
TraceElephant: 220 failure traces from three agent systems with complete execution data and reproducible environments, annotated with the responsible component and the decisive step.

### Key results
- Full traces vs. outputs only: approximately 66% vs. 54% agent accuracy and 30% vs. 17% step accuracy; the reported "+76%" is relative (13 percentage points).
- Five methods were compared: three prompting strategies, a static agent that searches the trace, and a dynamic agent that can also re-execute. The dynamic agent performed best, though access to a live environment adds little overall (30.3% → 33.3%).
- Early faults are the hardest to attribute: on Magentic-One, 8% for early faults, 19% for middle, and 52% for late.
- **Profile:** Known failure: yes · Re-runs: supported · Full trace: yes · Production: no

---

## Critical reflection

### Problem addressed
It identifies *what evidence* is required, independent of the attribution method.

### Strengths
- Knowing what each agent *received* distinguishes a faulty input (a symptom) from faulty reasoning (the fault).
- Outputs-only accuracy resembles Who&When's original results, suggesting that part of Who&When's difficulty stems from missing information.
- Agents that interact with the external world (web, code editing) account for most failures.

### Limitations
- Only three systems, benchmark tasks only, and a developer (white-box) perspective.
- Traces lack wall-clock timestamps.

### Opportunities for improvement
- Full traces incur storage, monetary, and privacy costs; which fields justify that cost remains open.

### Methodology
A controlled comparison: identical methods, varying only the evidence available to them.

### Practitioner perspective
A full trace comprises per-step inputs, outputs, and tool logs, typically captured by middleware such as an API gateway. In practice, outputs may be indistinguishable between legitimate and malicious users while inputs reveal the difference. Observability is a design decision made before deployment.

### Relation to other work
- [TelemetrySuffBench](telemetrysuffbench.html): identifies which fields matter most.
- [Who&When](who-and-when.html): the outputs-only benchmark.
- [Trajectory Analysis Survey](wang-trajectory-survey.html): from the same research group.

---

**Cite as:** Chen, M., Wang, J., Mu, F., et al. (2026). Seeing the whole elephant: A benchmark for failure attribution in LLM-based multi-agent systems. In *Proceedings of the Annual Meeting of the Association for Computational Linguistics (ACL)*. arXiv:2604.22708.
