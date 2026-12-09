---
title: Who&When
parent: Papers
nav_order: 13
---

# Which Agent Causes Task Failures and When? On Automated Failure Attribution of LLM Multi-Agent Systems (Who&When)
{: .no_toc }

- **Authors:** Shaokun Zhang, Ming Yin, Jieyu Zhang, Jiale Liu, Zhiguang Han, Jingyang Zhang, Beibin Li, Chi Wang, Huazheng Wang, Yiran Chen, Qingyun Wu
- **Venue / Year:** ICML 2025
- **Link:** [arXiv 2505.00212](https://arxiv.org/abs/2505.00212)
- **Status:** Read
- **Themes:** [Defining the problem](../themes.html#defining-the-problem-and-naming-failures)

> **One-line takeaway:** It defined the task (which agent, which step caused the failure) and showed that LLMs are bad at it.

1. TOC
{:toc}

---

## The paper

### Problem
When a multi-agent run fails, which agent made the mistake, and at which step?

### Key idea
The **decisive error**: the mistake that, if fixed, would turn the failure into a success (the earliest one, if there are several). Three ways to ask an LLM: all at once, step by step, and binary search.

### Key numbers
- Benchmark: 184 failed tasks from 127 multi-agent systems.
- Human labeling took 23–31 hours per annotator.
- Best results: 53.5% right agent, but only 14.2% right step. Some methods do worse than random.
- **Profile:** Known failure: yes · Re-runs: no · Full trace: yes · Production: no

---

## My reflection

### What problem does it solve?
It turned "why did the agent fail?" into a measurable task with a shared benchmark.

### What I liked
- It defined the problem and built the first benchmark. Almost every later paper tests on it.

### What I didn't like
- It assumes the failure is known and the log is complete.
- It assumes one decisive step. [DoVer](dover.html) argues this is often ill-posed.
- The definition says "if fixed," but the methods never fix and re-run anything.
- No production agents: tasks come from GAIA and AssistantBench.

### Where it could improve
- The labels are shaky in places. DoVer found many unclear cases, and AgentRx found labels that were not the real point of no return.

### How they approached it
Define the term carefully, build a labeled benchmark, then test simple LLM baselines against it. Later papers follow the same recipe.

### My thoughts from practice
In real incidents, the decisive fault is often far from where the failure shows up. A definition based on "what fix makes it pass" matches how engineers think about root cause.

### Connections
- [DoVer](dover.html), [CHIEF](chief.html), [FAMAS](famas.html), [AgenTracer](agentracer.html): all test on this benchmark.
- [TraceElephant](traceelephant.html): Who&When logs show only outputs.
