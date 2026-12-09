---
title: Who&When
parent: Papers
nav_order: 13
---

# Which Agent Causes Task Failures and When? On Automated Failure Attribution of LLM Multi-Agent Systems (Who&When)
{: .no_toc }

- **Authors:** Shaokun Zhang, Ming Yin, Jieyu Zhang, Jiale Liu, Zhiguang Han, Jingyang Zhang, Beibin Li, Chi Wang, Huazheng Wang, Yiran Chen, Qingyun Wu
- **Venue / Year:** International Conference on Machine Learning (ICML), 2025
- **Link:** [arXiv 2505.00212](https://arxiv.org/abs/2505.00212)
- **Status:** Read
- **Themes:** [Problem formulation and failure taxonomies](../themes.html#problem-formulation-and-failure-taxonomies)

> **Key takeaway.** The paper formalizes failure attribution (which agent, at which step) and shows that prompting LLMs performs poorly on it.

1. TOC
{:toc}

---

## Summary

### Problem
Given a failed multi-agent execution, identify the responsible agent and the step at which the decisive error occurred.

### Approach
The *decisive error* is defined as the error whose correction would turn the failure into a success (the earliest, if several exist). Three LLM prompting strategies are evaluated: all-at-once, step-by-step, and binary search.

### Key results
- Benchmark: 184 failed tasks from 127 multi-agent systems.
- Annotation required 23–31 hours per annotator.
- Best reported accuracy: 53.5% at the agent level and 14.2% at the step level, the latter averaged across settings that include runs without the ground-truth answer; some methods fall below random.
- Step-level attribution is intrinsically harder than agent-level: with 4 agents and 50 steps, random guessing yields 25% versus 2%, and the faulty step often appears correct when it executes.
- **Profile:** Known failure: yes · Re-runs: no · Full trace: yes · Production: no

---

## Critical reflection

### Problem addressed
It turns an informal debugging question into a measurable task with a shared benchmark.

### Strengths
- It defines the problem and provides the first benchmark; nearly all subsequent work evaluates against it.

### Limitations
- It assumes that the failure is known and that the log is complete.
- It assumes a single decisive step, a framing that [DoVer](dover.html) argues is often ill-posed.
- The definition is counterfactual ("if fixed"), yet the evaluated methods never apply a fix and re-execute.
- No production agents are included; tasks are drawn from GAIA and AssistantBench.

### Opportunities for improvement
- Label quality: later work identifies ambiguous cases ([DoVer](dover.html)) and labels that do not mark the true point of no return ([AgentRx](agentrx.html)).

### Methodology
Formal definition, then a labeled benchmark, then simple LLM baselines. The binary-search strategy resembles `git bisect`. Much subsequent work follows the same recipe.

### Practitioner perspective
In production incidents, the decisive fault is frequently distant from where the failure becomes visible. A counterfactual definition ("which correction would have prevented the failure?") aligns well with how engineers reason about root cause.

### Relation to other work
- [DoVer](dover.html), [CHIEF](chief.html), [FAMAS](famas.html), [AgenTracer](agentracer.html): evaluate on this benchmark.
- [TraceElephant](traceelephant.html): shows that these logs capture only agent outputs.

---

**Cite as:** Zhang, S., Yin, M., Zhang, J., et al. (2025). Which agent causes task failures and when? On automated failure attribution of LLM multi-agent systems. In *Proceedings of the International Conference on Machine Learning (ICML)*. arXiv:2505.00212.
