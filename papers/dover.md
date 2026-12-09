---
title: DoVer
parent: Papers
nav_order: 19
---

# DoVer: Intervention-Driven Auto Debugging for LLM Multi-Agent Systems
{: .no_toc }

- **Authors:** Ming Ma, Jue Zhang, Fangkai Yang, Yu Kang, Qingwei Lin, Saravan Rajmohan, Dongmei Zhang (Microsoft, Chinese Academy of Sciences)
- **Venue / Year:** International Conference on Learning Representations (ICLR), 2026
- **Link:** [arXiv 2512.06749](https://arxiv.org/abs/2512.06749)
- **Status:** Read
- **Themes:** [Failure attribution methods](../themes.html#failure-attribution-methods)

> **Key takeaway.** An attribution derived from a log is a hypothesis until it is tested by intervening in the run and re-executing.

1. TOC
{:toc}

---

## Summary

### Problem
Log-based attribution is never validated, and single-step attribution is often ill-posed because several distinct interventions can each repair the same failure.

### Approach
The trajectory is segmented at re-planning points, one hypothesis is formed per segment and translated into an intervention (an edited instruction or plan), a checkpoint is restored, the system is re-executed, and the hypothesis is labeled validated, partially validated, refuted, or inconclusive. Evaluation measures outcomes (failures converted to successes) rather than agreement with labels.

### Key results
- Failures repaired: 17.6% (Who&When), 27.5% (GAIA Level 1), 49% (mathematics, a different framework).
- 30–60% of hypotheses are validated or refuted; a hypothesis is validated when at least 2 of 3 replays succeed.
- Inconclusive outcomes are common: 58–67% on Who&When and 29% on GAIA Level 1.
- Cost: about 3 attempts × 3 replays ≈ 9 partial executions per failure.
- **Profile:** Known failure: yes · Re-runs: yes (targeted) · Full trace: yes, plus saved checkpoints · Production: no

---

## Critical reflection

### Problem addressed
It provides proof by execution, analogous to reproducing a defect in a staging environment.

### Strengths
- It offers a well-argued critique of single-decisive-step benchmarks.
- "Inconclusive" outcomes, where the agent did not follow the intervention, are reported honestly: the intervention was never actually tested.
- Re-execution exposed missing tools (scrolling, PDF reading); adding them resolved three cases.
- It identifies many ambiguous labels in Who&When: GPT-5 scored 53% on unambiguous cases and 7% on ambiguous ones.

### Limitations
- The procedure amounts to guided trial and error; incorrect hypotheses consume replays without yielding a result.
- Who&When logs lacked saved state, so the authors had to re-collect trajectories to make them replayable.
- Evaluation reuses the same few laboratories and frameworks as related work.

### Opportunities for improvement
- Greater diversity of frameworks, and evaluation on production systems.

### Methodology
Each attribution is treated as a falsifiable hypothesis and tested by intervention; success is measured by repair rather than label agreement.

### Practitioner perspective
Re-execution is safe only for read-only tasks; an agent that sends messages or transfers funds would repeat those actions, which requires a sandbox. Re-execution is therefore best positioned as a confirmation step after an initial diagnosis, not as the first diagnostic tool.

### Relation to other work
- [Who&When](who-and-when.html): the benchmark it critiques.
- [AgentDebug](agentdebug.html): the other intervention-based method.
- [AgentRx](agentrx.html): from the same organization.

---

**Cite as:** Ma, M., Zhang, J., Yang, F., et al. (2026). DoVer: Intervention-driven auto debugging for LLM multi-agent systems. In *Proceedings of the International Conference on Learning Representations (ICLR)*. arXiv:2512.06749.
