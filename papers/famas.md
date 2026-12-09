---
title: FAMAS
parent: Papers
nav_order: 16
---

# Who is Introducing the Failure? Automatically Attributing Failures of Multi-Agent Systems via Spectrum Analysis (FAMAS)
{: .no_toc }

- **Authors:** Yu Ge, Linna Xie, Zhong Li, Yu Pei, Tian Zhang
- **Venue / Year:** arXiv, 2025 (*preprint*)
- **Link:** [arXiv 2509.13782](https://arxiv.org/abs/2509.13782)
- **Status:** Read
- **Themes:** [Finding which step caused a failure](../themes.html#finding-which-step-caused-a-failure)

> **One-line takeaway:** Treat agent actions like lines of code: re-run 20 times, and actions common in failing runs are suspicious.

1. TOC
{:toc}

---

## The paper

### Problem
Find the failing agent and action without asking one LLM for its opinion.

### Key idea
Spectrum-based fault localization (SBFL) from classic software debugging. Re-run the failed task k = 20 times, turn logs into agent–action–state triples, and score each action: common in failing runs, rare in successful ones = suspicious.

### Key numbers
- Who&When: 57.6% agent-level, 29.4% step-level; beats 12 baselines with no training.
- Step accuracy about double Who&When's best (29.4% vs. 14.2%).
- Cost: about 105 minutes per failure on average, and 6–8× the tokens of reasoning-based methods.
- **Profile:** Known failure: yes · Re-runs: yes, 20 times · Full trace: yes · Production: no

---

## My reflection

### What problem does it solve?
It brings a proven software engineering technique to agents.

### What I liked
- Statistics over many runs, not one LLM's opinion.
- No training needed.
- A well-understood idea, so its strengths and limits are known.

### What I didn't like
- Expensive: 100 failures a day would need roughly 175 hours of replay.
- Needs a known failure and a replayable environment.

### Where it could improve
- *To add.*

### How they approached it
Take a classic technique, adapt the formula to agents (agent behavior plus action behavior), and compare against many baselines.

### My thoughts from practice
In production, each re-run repeats the agent's real-world actions. Reading-only methods avoid that.

### Connections
- Jones, Harrold & Stasko (ICSE 2002): the original SBFL paper.
- [CHIEF](chief.html): fewer tokens; FAMAS still wins step-level on the hand-crafted subset.
- [Flaky Tests](flaky-tests.html): re-running the same thing and getting different results.
