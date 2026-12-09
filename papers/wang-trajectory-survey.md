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
- **Themes:** [Maps of the field](../themes.html#maps-of-the-field)

> **One-line takeaway:** Agents are harder to debug than normal software, step-level fault finding is still weak, and the field is asking software engineers for help.

1. TOC
{:toc}

---

## The paper

### Problem
How do we analyze what an agent did during a run, find why it failed, and use that to improve it?

### Key idea
A map of 55 papers (early 2025 to April 2026) along five dimensions: failure taxonomy, failure attribution, system enhancement, monitoring tools, and datasets and benchmarks. Failure attribution methods fall into four families: pattern analysis, LLM reasoning, model fine-tuning, and dynamic runtime methods.

### Key numbers
- 55 papers reviewed, 5 dimensions, 4 families of attribution methods.
- Step-level attribution accuracy is still limited across the field.

---

## My reflection

### What problem does it solve?
It gives a newcomer one map of a field that is moving very fast.

### What I liked
- The four families give a clean way to compare methods that look very different.
- It explains plainly why agents are harder to debug: runs are not repeatable, logs are long natural-language conversations, breakpoints and deterministic replay often don't work, and mistakes spread silently.
- Its closing call: software engineers should bring fault-localization know-how to agents. That fits my background.

### What I didn't like
- *To add.*

### Where it could improve
- *To add.*

### How they approached it
A structured literature review, organized by dimension rather than by paper.

### My thoughts from practice
Every reason it gives for why agents are hard (non-repeatable runs, mistakes that surface far from where they started) is also true of large distributed systems. The difference is that agent logs are prose, not stack traces.

### Connections
- [AgentOps Survey](agentops-survey.html): the same field seen from operations.
- [CHIEF](chief.html) and [TraceElephant](traceelephant.html): from the same research group.
