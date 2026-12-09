---
title: DoVer
parent: Papers
nav_order: 19
---

# DoVer: Intervention-Driven Auto Debugging for LLM Multi-Agent Systems
{: .no_toc }

- **Authors:** Ming Ma, Jue Zhang, Fangkai Yang, Yu Kang, Qingwei Lin, Saravan Rajmohan, Dongmei Zhang (Microsoft, Chinese Academy of Sciences)
- **Venue / Year:** ICLR 2026
- **Link:** [arXiv 2512.06749](https://arxiv.org/abs/2512.06749)
- **Status:** Read
- **Themes:** [Finding which step caused a failure](../themes.html#finding-which-step-caused-a-failure)

> **One-line takeaway:** A blame read from a log is only a hypothesis until you edit the run, replay it, and see if it succeeds.

1. TOC
{:toc}

---

## The paper

### Problem
Log-only attribution is never tested, and single-step blame is often ill-posed: several different fixes can each repair the same failure.

### Key idea
Split the run at re-planning points, form one hypothesis per attempt, turn it into a fix (an edited instruction or plan), restore a checkpoint, replay, and label the hypothesis validated, partly validated, refuted, or inconclusive. Measure outcomes (failures flipped to successes), not label accuracy.

### Key numbers
- Failures fixed: 17.6% (Who&When), 27.5% (GAIA Level 1), 49% (math, a different framework).
- Validates or refutes 30–60% of hypotheses.
- Cost: about 3 attempts × 3 replays ≈ 9 partial runs per failure.
- **Profile:** Known failure: yes · Re-runs: yes (targeted) · Full trace: yes, plus saved checkpoints · Production: no

---

## My reflection

### What problem does it solve?
It gives proof by execution, like reproducing a bug in staging.

### What I liked
- The ill-posed critique of one-decisive-step benchmarks.
- "Inconclusive" means the agent didn't follow the fix, so the fix was never really tested, like a patch that never deployed.
- Replays revealed missing tools (scroll to bottom, read PDF). Adding them solved 3 cases.
- It found many unclear labels in Who&When: GPT-5 scored 53% on clear cases vs. 7% on unclear ones.

### What I didn't like
- Guided trial and error: wrong guesses waste replays and give no result.
- Who&When logs had no saved state, so the authors had to re-collect runs to replay them.
- The same few labs and the same framework again.

### Where it could improve
- More variety: different frameworks and real production systems.

### How they approached it
Treat each blame as a hypothesis and test it by intervention, then measure repairs instead of label matches.

### My thoughts from practice
Replays are safe only for read-only tasks. An agent that sends messages or moves money would do it again. It needs a sandbox. I see re-running as a confirmation step after a good diagnosis, not a first tool.

### Connections
- [Who&When](who-and-when.html): the benchmark it critiques.
- [AgentDebug](agentdebug.html): the other re-run method.
- [AgentRx](agentrx.html): also Microsoft.
