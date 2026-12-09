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
- **Themes:** [Production triage and evaluation](../themes.html#production-triage-and-evaluation)

> **Key takeaway.** Since not every run can be reviewed, inexpensive signals computed without LLM calls select the runs most worth reviewing.

1. TOC
{:toc}

---

## Summary

### Problem
In production, teams cannot review every agent run. Which runs should be reviewed first?

### Approach
Signals computed without LLM calls: interaction (misalignment, stagnation, disengagement, satisfaction), execution (failure, looping), and environment (resource exhaustion). Signals flag runs for review rather than score quality. The broader goal is to convert production runs into training data.

### Key results
- Informative runs selected: 82% (signals), 74% (long-conversation heuristic), 54% (random).
- Among *successful* runs: 67% / 50% / 41%, indicating runs that passed yet contained defects.
- 1.52× fewer reviews per informative run.
- **Profile:** Known failure: no · Re-runs: no · Full trace: interaction and tool events · Production: industry authors, benchmark data

---

## Critical reflection

### Problem addressed
It addresses triage: allocating scarce human review effort.

### Strengths
- Written by an industry team for a genuine production need.
- Inexpensive enough to compute on every trace, analogous to counters and alert rules.
- Environment-caused issues (rate limits, outages) are excluded from training, correctly separating triggers from agent faults.

### Limitations
- Phrase matching may miss how users actually express dissatisfaction (politeness, sarcasm, silence); evaluation uses LLM-simulated users (τ-bench), so these signals are under-tested.
- The difference from the simple heuristic is not statistically significant (p = 0.23), and expert agreement is moderate.
- Fluent but factually incorrect runs are missed, as the authors acknowledge.

### Opportunities for improvement
- Combining signals with validators and outcome checks.
- Signals operate within a single run; patterns visible only across many runs are out of scope.

### Methodology
Rule-based and repetition-based detectors compared against heuristic and random sampling.

### Practitioner perspective
The design corresponds to tiered alerting in operations: inexpensive signals on every run, an LLM judge on flagged runs, and human review of the highest-priority cases.

### Relation to other work
- [AgentDiagnose](agentdiagnose.html): the LLM-judge tier.
- [Measuring Agents in Production](measuring-agents-in-production.html): motivates the need for triage.

---

**Cite as:** Chen, S., Hafeez, A., & Paracha, S. (2026). Signals: Trajectory sampling and triage for agentic interactions. *arXiv:2604.00356*.
