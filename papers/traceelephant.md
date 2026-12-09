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
- **Themes:** [What must be recorded](../themes.html#what-must-be-recorded)

> **One-line takeaway:** You can't find what you didn't record: full traces nearly double step-level accuracy.

1. TOC
{:toc}

---

## The paper

### Problem
Who&When logs show only agent outputs. Developers debug with full traces: inputs, prompts, tool calls, environment.

### Key idea
TraceElephant: 220 failure traces from 3 agent systems with full execution data and reproducible environments, labeled with the responsible component and decisive step.

### Key numbers
- Full traces vs. outputs only: about 66% vs. 54% agent, 30% vs. 17% step. "+76%" is relative (13 points).
- Re-running in the environment adds only a little more (30.3% → 33.3%).
- Early faults are the hardest to find.
- **Profile:** Known failure: yes · Re-runs: supported · Full trace: yes · Production: no

---

## My reflection

### What problem does it solve?
It shows *what evidence* matters, not just which method.

### What I liked
- Knowing what each agent was **given** separates a bad input (a symptom) from bad reasoning (the fault).
- Outputs-only scores look like Who&When's own numbers. So part of Who&When's difficulty is missing information.
- Agents that touch the outside world (web, code editing) cause most failures.

### What I didn't like
- Only 3 systems; benchmarks only; the developer's view, not black-box.
- No clock timestamps in the traces.

### Where it could improve
- Full traces cost storage, money and privacy. Which fields are worth it?

### How they approached it
Same methods, more evidence: a controlled comparison of what the method can see.

### My thoughts from practice
Full trace = per-step inputs, outputs and tool logs, captured by middleware like an API gateway. In practice, outputs can look the same for a normal user and an attacker; the inputs show the difference. Observability is a design decision.

### Connections
- [TelemetrySuffBench](telemetrysuffbench.html): the right fields matter more than more logs.
- [Who&When](who-and-when.html): the outputs-only benchmark.
- [Trajectory Analysis Survey](wang-trajectory-survey.html): same research group.
