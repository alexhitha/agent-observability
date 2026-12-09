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
- **Themes:** [Finding which step caused a failure](../themes.html#finding-which-step-caused-a-failure)

> **One-line takeaway:** Stop reading the log as a flat list; rebuild it as a causal graph and separate the root cause from symptoms.

1. TOC
{:toc}

---

## The paper

### Problem
Reading a long log top to bottom mixes up root causes with errors that only spread from them.

### Key idea
Three steps: (1) build a hierarchical causal graph of subtasks and data dependencies; (2) search it top-down, checking each subtask against LLM-written "virtual oracles"; (3) counterfactual screening to separate the true root cause from propagated symptoms.

### Key numbers
- Who&When algorithm-generated subset: 76.8% agent, 52.0% step (with the correct answer); 45.6% step without it.
- Hand-crafted subset: 77.6% agent, 29.3% step. FAMAS still wins there at step level (41.4%).
- No replays, no training.
- **Profile:** Known failure: yes · Re-runs: no · Full trace: yes · Production: no

---

## My reflection

### What problem does it solve?
Best accuracy without replays or training, and it separates cause from symptom.

### What I liked
- Root cause vs. propagated symptom is the right distinction.
- It still works without the correct final answer, only a little lower. Production rarely has one.

### What I didn't like
- An LLM writes the checklist and an LLM checks against it. Who checks the checker? (the test oracle problem)
- Its retrieval examples come from GAIA and AssistantBench, the same sources as Who&When. That could act like data leakage, so it may do worse on new tasks.
- Still text reasoning: no proof by execution.

### Where it could improve
- Production systems could require a reviewed plan or rules before launch, like a design review. That would give a checklist people trust. It fits short structured workflows; it is harder for open-ended agents, and plans go stale.

### How they approached it
Structure first (the graph), then search, then a counterfactual check. Table 1 compares every family on Who&When, which is very useful.

### My thoughts from practice
Engineers debug with a dependency picture in their head. Making it explicit is the right move. Frameworks that already store the workflow as a graph could give this structure directly.

### Connections
- [Who&When](who-and-when.html): the benchmark.
- [FAMAS](famas.html): 6–8× more tokens.
- [AgentRx](agentrx.html): also checks "was it fixed later?"
