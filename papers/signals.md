---
title: Signals
parent: Papers
nav_order: 23
---

# Signals: Trajectory Sampling and Triage for Agentic Interactions
{: .no_toc }

- **Authors:** Shuguang Chen, Adil Hafeez, Salman Paracha (DigitalOcean)
- **Venue / Year:** arXiv, 2026 (*preprint*)
- **Link:** [arXiv 2604.00356](https://arxiv.org/abs/2604.00356)
- **Status:** Read
- **Themes:** [Which runs to look at](../themes.html#which-runs-to-look-at)

> **One-line takeaway:** You can't review every run; cheap signals with no LLM calls pick the ones worth a look.

1. TOC
{:toc}

---

## The paper

### Problem
In production, teams cannot review every agent run. Which ones first?

### Key idea
Signals computed without any LLM calls: interaction (misalignment, stagnation, disengagement, satisfaction), execution (failure, loop), and environment (exhaustion). They are not quality scores; they flag runs worth reviewing. The bigger goal is turning production runs into training data.

### Key numbers
- Useful runs found: 82% with signals, 74% with a long-conversation heuristic, 54% random.
- Among *successful* runs: 67% / 50% / 41%. Passed, but still buggy.
- 1.52× fewer reviews per useful run.
- **Profile:** Known failure: no · Re-runs: no · Full trace: interaction and tool events · Production: industry authors, benchmark data

---

## My reflection

### What problem does it solve?
Triage: where to spend scarce human review time.

### What I liked
- Written by an industry team for a real production need.
- Cheap enough to run on every trace, like counters and alert rules.
- Environment problems (rate limits, outages) are kept out of training: not the agent's fault.

### What I didn't like
- Phrase matching misses how people really talk: politeness, sarcasm, silent users. Tests use LLM-simulated users (τ-bench), so emotion signals are under-tested.
- Signals vs. the simple heuristic is not statistically significant (p = 0.23); expert agreement is moderate.
- It misses fluent but factually wrong runs (the authors say so too).

### Where it could improve
- Pair with validators and outcome checks.
- It looks inside one run at a time. Patterns that only appear across many runs are out of reach.

### How they approached it
Rules and repetition checks, compared against heuristic and random sampling.

### My thoughts from practice
This is tiered alerting: cheap signals on every run, an LLM judge on the flagged ones, a human on the top few.

### Connections
- [AgentDiagnose](agentdiagnose.html): the LLM-judge tier.
- [Measuring Agents in Production](measuring-agents-in-production.html): why triage matters.
