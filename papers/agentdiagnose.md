---
title: AgentDiagnose
parent: Papers
nav_order: 24
---

# AgentDiagnose: An Open Toolkit for Diagnosing LLM Agent Trajectories
{: .no_toc }

- **Authors:** Tianyue Ou, Wanyao Guo, Apurva Gandhi, Graham Neubig, Xiang Yue (Carnegie Mellon University)
- **Venue / Year:** EMNLP 2025, System Demonstrations
- **Link:** [ACL Anthology](https://aclanthology.org/2025.emnlp-demos.15/)
- **Status:** Read
- **Themes:** [Which runs to look at](../themes.html#which-runs-to-look-at) · [Evaluating without an answer key](../themes.html#evaluating-agents-without-an-answer-key)

> **One-line takeaway:** Go beyond pass/fail: score how well the agent worked, with no answer key.

1. TOC
{:toc}

---

## The paper

### Problem
Pass/fail is too coarse, and production runs have no answer key.

### Key idea
An LLM judge (with a rubric, 1–5) scores five skills: backtracking and exploration, task decomposition, observation reading, self-verification, and objective quality. Visual tools (word clouds, maps, timelines) show patterns across many runs. Web domain for now.

### Key numbers
- Agreement with humans r = 0.57 on 30 runs (0.78 for task decomposition, 0.39 for backtracking).
- Fine-tuning on the top 13% of runs it picked beats using all the data, but the gain is small (7.8% → 8.7% on WebArena).
- **Profile:** Known failure: no · Re-runs: no · Full trace: yes · Production: no

---

## My reflection

### What problem does it solve?
Quality scoring without an answer key.

### What I liked
- No answer key needed.
- An open tool.
- The dashboard looks across many runs, not one at a time.

### What I didn't like
- The scores come from an LLM judge: who checks the judge? One LLM call per run.
- Only 30 human-annotated runs.
- "Objective quality" scores the task, not the agent: a clear ticket vs. a vague one.

### Where it could improve
- Rates quality, not the faulty step. Web only. No production data.

### How they approached it
A toolkit paper: define skills, score with a judge, visualize.

### My thoughts from practice
The five skills map to software habits: backtracking = retry with a different strategy; decomposition = small functions; observation reading = parsing a response; self-verification = assertions.

### Connections
- [Signals](signals.html): the cheap tier before the judge.
- [AgentRx](agentrx.html): misreading tool output again.
