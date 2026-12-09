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
- **Themes:** [Production triage and evaluation](../themes.html#production-triage-and-evaluation)

> **Key takeaway.** Evaluation beyond pass/fail: agent competence is scored without a reference answer.

1. TOC
{:toc}

---

## Summary

### Problem
Binary task success is too coarse, and production runs lack a ground-truth answer.

### Approach
An LLM judge (Gemini 2.5 Pro with a rubric, 1–5) scores five competencies: backtracking and exploration, task decomposition, observation reading, self-verification, and objective quality. Visualizations (word clouds, embedding maps, timelines) expose patterns across many runs. Currently limited to the web domain.

### Key results
- Correlation with human ratings r = 0.57 on 30 trajectories (0.78 for task decomposition, 0.39 for backtracking).
- Fine-tuning on the top 13% of selected trajectories outperforms using all data, though the gain is small (7.8% → 8.7% on WebArena).
- **Profile:** Known failure: no · Re-runs: no · Full trace: yes · Production: no

---

## Critical reflection

### Problem addressed
It provides quality assessment in the absence of ground truth.

### Strengths
- No reference answer is required.
- It is released as an open toolkit.
- Visualizations support analysis across many runs, not only within one.

### Limitations
- Scores depend on an LLM judge, which raises the question of how the judge is validated, and require one LLM call per run.
- Human validation covers only 30 trajectories.
- "Objective quality" assesses the task specification rather than the agent.

### Opportunities for improvement
- It assesses quality rather than localizing the faulty step; it is limited to the web domain and to non-production data.

### Methodology
A toolkit contribution: define competencies, score them with an LLM judge, and visualize the results.

### Practitioner perspective
The five competencies correspond to familiar engineering practices: backtracking resembles retrying with an alternative strategy, decomposition resembles modular design, observation reading resembles response parsing, and self-verification resembles assertions.

### Relation to other work
- [Signals](signals.html): the inexpensive tier that precedes an LLM judge.
- [AgentRx](agentrx.html): also identifies misreading of tool output.

---

**Cite as:** Ou, T., Guo, W., Gandhi, A., Neubig, G., & Yue, X. (2025). AgentDiagnose: An open toolkit for diagnosing LLM agent trajectories. In *Proceedings of EMNLP 2025: System Demonstrations*.
