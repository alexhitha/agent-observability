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
- **Themes:** [Defining the problem](../themes.html#defining-the-problem-and-naming-failures)

> **One-line takeaway:** A shared list of names for how multi-agent systems fail, like error codes.

1. TOC
{:toc}

---

## The paper

### Problem
Multi-agent frameworks fail often, but there was no common vocabulary for how.

### Key idea
MAST, a taxonomy of 14 failure modes in 3 groups, built from expert annotation of 150 traces. An LLM-as-a-judge, checked against humans, then labels the rest.

### Key numbers
- 3 groups: system design issues (44.2%), inter-agent misalignment (32.3%), task verification (23.5%).
- Expert agreement κ = 0.88; LLM judge vs. humans κ = 0.77.
- MAST-Data: 1,642 traces from 7 frameworks.
- Popular frameworks fail 41%–86.7% of tasks.
- **Profile:** Known failure: yes · Re-runs: no · Full trace: yes · Production: no

---

## My reflection

### What problem does it solve?
It gives the field shared names for failures.

### What I liked
- Shared vocabulary, like error codes. It makes failures countable and comparable.
- High agreement between experts, then a judge checked against them.

### What I didn't like
- It says *what kind* of failure happened, not *which step* caused it.
- Open-source frameworks on coding, math and general tasks; not production.

### Where it could improve
- *To add.*

### How they approached it
Grounded theory on real traces: label, group, agree, then automate the labeling with an LLM judge.

### My thoughts from practice
Every operations team ends up with its own failure categories. Here the categories are about team design (how agents are organized), not about one agent's thinking.

### Connections
- [AgentDebug](agentdebug.html): a taxonomy for one agent's thinking (memory, planning, action).
- [AgentRx](agentrx.html): a taxonomy for the critical step.
- [Measuring Agents in Production](measuring-agents-in-production.html): same Berkeley group.
