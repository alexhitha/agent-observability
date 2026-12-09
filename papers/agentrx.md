---
title: AgentRx
parent: Papers
nav_order: 18
---

# AgentRx: Diagnosing AI Agent Failures from Execution Trajectories
{: .no_toc }

- **Authors:** Shraddha Barke, Arnav Goyal, Alind Khare, Avaljot Singh, Suman Nath, Chetan Bansal (Microsoft, UIUC)
- **Venue / Year:** 2026; listed by Microsoft Research for EMNLP 2026, and presented at an ICML 2026 workshop
- **Link:** [arXiv 2602.02475](https://arxiv.org/abs/2602.02475) · [code](https://github.com/microsoft/AgentRx)
- **Status:** Read
- **Themes:** [Failure attribution methods](../themes.html#failure-attribution-methods)

> **Key takeaway.** Analogous to automated unit testing of a completed run: each step is checked against explicit constraints, and every verdict is supported by evidence.

1. TOC
{:toc}

---

## Summary

### Problem
LLM judges attribute failures without justification. Can attribution be made auditable?

### Approach
Domain policies and tool schemas are compiled into checkable constraints, each consisting of a guard (when it applies) and an assertion (what must hold). Simple constraints are checked programmatically and fuzzy ones by an LLM. An LLM judge then uses the resulting evidence log to identify the first unrecoverable step and its failure category.

### Key results
- Benchmark: 170 annotated failed trajectories across 11 settings and 9 failure categories (κ = 0.89).
- Step accuracy: τ-bench 18.8 → 42.7, Magentic-One 22.7 → 36.4, Flash 64.3 → 82.5, RelWork 32.6 → 61.5; the reported "+75%" is the average relative gain.
- A policy document helps where one exists: on τ-bench the evidence report raised step accuracy from 29.9 to 42.7, whereas on Flash, which has none, the change was 80.2 to 81.7.
- The most frequent failure category is misinterpretation of tool output.
- **Profile:** Known failure: yes · Re-runs: no · Full trace: yes, plus policy and tool schemas · Production: partly (an incident-management setting)

---

## Critical reflection

### Problem addressed
It makes failure diagnosis auditable.

### Strengths
- Each verdict cites the violated constraint and its evidence, which closely matches how engineers debug with rules and logs.
- The judge may overrule a violation that was later corrected, treating it as a symptom rather than a cause.
- It shows that Who&When labels sometimes do not mark the true point of no return, so "root cause" depends on its definition.

### Limitations
- It requires high-quality constraints for each domain.
- Noisy or downstream violations can mislead the judge, much as a flaky test misleads a developer.
- Accuracy on Magentic-One remains around 36%; long runs remain difficult.
- The authors also note that the 9 categories may not cover new domains, that LLM cost is significant, that explanations should not be over-trusted, and that logs contain private data.

### Opportunities for improvement
- The method detects violated constraints but cannot detect a constraint that was never specified. In practice, missing rules are among the hardest faults to find.

### Methodology
Software testing concepts (guards, assertions, test reports) applied to a completed trajectory, with an LLM interpreting the report.

### Practitioner perspective
Tool outputs are typically long, loosely structured JSON, so misinterpretation is expected. A practical mitigation is to avoid using the LLM as the parser and to validate tool output programmatically, as is standard for API responses.

### Relation to other work
- [CHIEF](chief.html): also separates causes from later symptoms.
- [Who&When](who-and-when.html): label quality.
- [MAST](mast.html): an alternative failure taxonomy.

---

**Cite as:** Barke, S., Goyal, A., Khare, A., Singh, A., Nath, S., & Bansal, C. (2026). AgentRx: Diagnosing AI agent failures from execution trajectories. *arXiv:2602.02475*.
