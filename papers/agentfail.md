---
title: AgentFail
parent: Papers
nav_order: 25
---

# Demystifying the Lifecycle of Failures in Platform-Orchestrated Agentic Workflows (AgentFail)
{: .no_toc }

- **Authors:** Xuyan Ma, Xiaofei Xie, Yawen Wang, Junjie Wang, Boyu Wu, Mingyang Li, Qing Wang
- **Venue / Year:** arXiv, 2025 (*preprint*)
- **Link:** [arXiv 2509.23735](https://arxiv.org/abs/2509.23735)
- **Status:** Summary only (not yet read in depth)
- **Themes:** [Problem formulation and failure taxonomies](../themes.html#problem-formulation-and-failure-taxonomies)

> **Key takeaway.** A taxonomy of root causes, not symptoms, for agent workflows built on low-code platforms, organized around how each failure is repaired.

1. TOC
{:toc}

---

## Summary

### Problem
How do failures in agentic workflows built on low-code platforms (Dify, Coze) manifest, what causes them, and how are they repaired?

### Approach
An empirical study of 307 failure traces, each annotated by experts over multiple rounds with failure location, root cause, and repair strategy. Failure is judged by crashes, by ground truth where available, and otherwise by majority vote of several LLM judges. The root location is the decisive node: the one whose correction repairs the outcome.

### Key results
- A three-level, repair-oriented root-cause taxonomy: agent-level (most common: knowledge and reasoning limits, poor prompt design), structure-level (missing input validation, unreasonable node dependencies), and platform-level (network, resources, service availability; least common).
- Automated root-cause identification by an LLM rises from 9.6% unguided to 27.4% when given the taxonomy; knowing the location alone helps less. The authors conclude that root-cause identification is fundamentally a semantic reasoning task, not only a localization problem.
- Agent-level causes are easier to repair than structure-level ones.
- Design guidelines: modular prompts, explicit validation, comprehensive checks, and progressive design.
- **Profile:** Known failure: yes · Re-runs: yes (to label root locations) · Full trace: yes · Production: no (real platforms, but not real users)

---

## Critical reflection

### Problem addressed
It moves from naming symptoms to naming root causes, and links each cause to a repair.

### Strengths
- It explicitly critiques symptom-level taxonomies such as MAST.
- Organizing causes by repair makes the taxonomy actionable.
- Its conclusion that the *why* requires semantic reasoning, not only a location, is well supported by its results.

### Limitations
- "Real-world" refers to real platforms, not real users: 293 of 307 traces (95%) come from the authors' own runs on public benchmarks and constructed question sets, and the remaining 14 are community workflows re-executed by the authors.
- Every task has an oracle (ground truth or LLM votes), so failures that look like successes cannot appear in the dataset.

### Opportunities for improvement
- *To be completed after an in-depth reading.*

### Methodology
The same recipe as MAST (collect traces, then build a taxonomy), taken one level deeper to causes and repairs.

### Practitioner perspective
Seeing the real root cause often requires domain knowledge, not only knowing where the failure occurred. The design guidelines (modular prompts, explicit validation) mirror established practice for conventional systems.

### Relation to other work
- [MAST](mast.html): the symptom-level taxonomy it critiques.
- [Trajectory Analysis Survey](wang-trajectory-survey.html) and [CHIEF](chief.html): from the same research group.

---

**Cite as:** Ma, X., Xie, X., Wang, Y., et al. (2025). Demystifying the lifecycle of failures in platform-orchestrated agentic workflows. *arXiv:2509.23735*.
