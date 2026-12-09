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
- **Themes:** [Failure attribution methods](../themes.html#failure-attribution-methods)

> **Key takeaway.** Agent actions are treated like program statements: across 20 re-executions, actions frequent in failing runs and rare in successful ones are ranked as suspicious.

1. TOC
{:toc}

---

## Summary

### Problem
Attribute failures to agents and actions without relying on a single LLM's judgment.

### Approach
Spectrum-based fault localization (SBFL), adapted from classical software debugging. The failed task is re-executed k = 20 times, logs are abstracted into agent–action–state triples, and each action receives a suspiciousness score that combines agent-level and action-level behavior.

### Key results
- Who&When: 57.6% agent-level and 29.4% step-level accuracy, outperforming 12 baselines without training.
- About 1.5× the step-level accuracy of the best Who&When method in the same setting (the paper reports +49%). The often-quoted 14.2% for Who&When is an average that includes settings without the ground-truth answer, so it is not the right comparison point.
- Spectrum analysis itself takes under a minute; nearly all of the cost is re-execution.
- Cost: about 105 minutes per failure on average and 6–8× the tokens of reasoning-based methods.
- **Profile:** Known failure: yes · Re-runs: yes, 20 times · Full trace: yes · Production: no

---

## Critical reflection

### Problem addressed
It transfers an established software engineering technique to agent systems.

### Strengths
- Attribution rests on statistics over many executions rather than one model's opinion.
- No training is required.
- The underlying technique is well understood, so its strengths and failure modes are known.

### Limitations
- High cost: 100 failures per day would require roughly 175 hours of re-execution (38 minutes for simple cases, up to 248 minutes for complex ones).
- It requires a known failure and a replayable environment.
- Evaluation is limited to Who&When; no production agents.

### Opportunities for improvement
- Lower re-execution cost, and a safe execution environment (a sandbox) before the method could be applied where actions have real-world side effects.

### Methodology
Adaptation of a classical technique, with a suspiciousness formula modified for multi-agent behavior, evaluated against a broad set of baselines.

### Practitioner perspective
In production, each re-execution repeats the agent's real-world actions; methods that only read the trace avoid this risk.

### Relation to other work
- Jones, Harrold & Stasko (2002): the original SBFL work (see [References](../references.html)).
- [CHIEF](chief.html): lower token cost, though FAMAS remains stronger at the step level on the hand-crafted subset.
- [Flaky Tests](flaky-tests.html): repeated execution of identical inputs with differing outcomes.

---

**Cite as:** Ge, Y., Xie, L., Li, Z., Pei, Y., & Zhang, T. (2025). Who is introducing the failure? Automatically attributing failures of multi-agent systems via spectrum analysis. *arXiv:2509.13782*.
