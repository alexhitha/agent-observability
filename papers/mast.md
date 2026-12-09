---
title: MAST
parent: Papers
nav_order: 14
---

# Why Do Multi-Agent LLM Systems Fail? (MAST)
{: .no_toc }

- **Authors:** Mert Cemri, Melissa Z. Pan, Shuyi Yang, Lakshya A Agrawal, Bhavya Chopra, Rishabh Tiwari, Kurt Keutzer, Aditya Parameswaran, Dan Klein, Kannan Ramchandran, Matei Zaharia, Joseph E. Gonzalez, Ion Stoica
- **Venue / Year:** NeurIPS 2025, Datasets and Benchmarks Track
- **Link:** [arXiv 2503.13657](https://arxiv.org/abs/2503.13657)
- **Status:** Read
- **Themes:** [Problem formulation and failure taxonomies](../themes.html#problem-formulation-and-failure-taxonomies)

> **Key takeaway.** A shared taxonomy of multi-agent failure modes, analogous to standardized error codes.

1. TOC
{:toc}

---

## Summary

### Problem
Multi-agent frameworks fail frequently, but the field lacked a common vocabulary to describe how.

### Approach
MAST, a taxonomy of 14 failure modes in 3 categories, derived from expert annotation of 150 traces. An LLM-as-a-judge, validated against human annotators, labels the remaining data.

### Key results
- Categories: system design issues (44.2%), inter-agent misalignment (32.3%), task verification (23.5%).
- Inter-annotator agreement κ = 0.88; LLM judge vs. humans κ = 0.77.
- MAST-Data: 1,642 traces from 7 frameworks.
- Popular frameworks fail on 41%–86.7% of tasks.
- Most failures stem from system design rather than model capability: a stronger LLM does not supply a missing termination condition or absent verification.
- Gains of multi-agent over single-agent configurations are often minimal.
- **Profile:** Known failure: yes · Re-runs: no · Full trace: yes · Production: no

---

## Critical reflection

### Problem addressed
It establishes a shared vocabulary for multi-agent failures.

### Strengths
- Standardized categories make failures countable and comparable across systems.
- The taxonomy is grounded in high-agreement expert annotation before automation, and the human-then-LLM-judge annotation pipeline is reusable.
- Verification failures are a first-class category: agents frequently claim success without checking.

### Limitations
- It characterizes *what kind* of failure occurred, not *which step* caused it.
- Evaluation uses open-source frameworks on coding, mathematics, and general tasks rather than production systems.
- Category percentages differ across the paper's figures because they count different sets of runs; the main figure (p. 2) is the reference.
- The taxonomy is shaped by multi-agent systems. Single-agent, multi-step pipelines need adapted categories, for example for perception and intent errors, where misalignment occurs between steps rather than between agents.
- Its failure modes describe symptoms (for example, step repetition) rather than root causes, a critique made by later work ([AgentFail](agentfail.html)).

### Opportunities for improvement
- Validation of the taxonomy on production traces, since it is derived entirely from research frameworks and benchmark tasks.

### Methodology
Grounded theory on execution traces (label, group, reconcile), followed by automated labeling with a validated LLM judge.

### Practitioner perspective
Operations teams typically develop their own failure categories over time. MAST's categories concern how agents are organized as a team, rather than the reasoning of an individual agent.

### Relation to other work
- [AgentFail](agentfail.html): a root-cause taxonomy that builds on and critiques MAST.
- [AgentDebug](agentdebug.html): a taxonomy of single-agent reasoning errors.
- [AgentRx](agentrx.html): a taxonomy of the critical step.
- [Measuring Agents in Production](measuring-agents-in-production.html): from the same research group.

---

**Cite as:** Cemri, M., Pan, M. Z., Yang, S., et al. (2025). Why do multi-agent LLM systems fail? In *Advances in Neural Information Processing Systems (NeurIPS), Datasets and Benchmarks Track*. arXiv:2503.13657.
