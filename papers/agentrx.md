---
title: AgentRx
parent: Papers
nav_order: 18
---

# AgentRx: Diagnosing AI Agent Failures from Execution Trajectories
{: .no_toc }

- **Authors:** Shraddha Barke, Arnav Goyal, Alind Khare, Avaljot Singh, Suman Nath, Chetan Bansal (Microsoft, UIUC)
- **Venue / Year:** 2026; listed by Microsoft Research for EMNLP 2026, and presented at an ICML 2026 workshop
- **Link:** [arXiv 2602.02475](https://arxiv.org/abs/2602.02475) · [code](https://github.com/microsoft/AgentRx)
- **Status:** Read
- **Themes:** [Finding which step caused a failure](../themes.html#finding-which-step-caused-a-failure)

> **One-line takeaway:** Automated unit tests for one finished run: check every step against rules, and blame with evidence.

1. TOC
{:toc}

---

## The paper

### Problem
LLM judges blame steps without showing why. Can the verdict come with evidence?

### Key idea
Turn the domain's policy and tool schemas into checkable rules: a guard (when, like `if`) plus an assertion (what must hold, like `assert`). Simple rules are checked by code, fuzzy ones by an LLM. An LLM judge uses the resulting test report to name the first unrecoverable step and its failure category.

### Key numbers
- Benchmark: 170 annotated failed runs across 11 settings, 9 failure types, κ 0.89.
- Step accuracy: τ-bench 18.8 → 42.7, Magentic 22.7 → 36.4, Flash 64.3 → 82.5. "+75%" is the average **relative** gain.
- Most common failure: misreading tool output.
- **Profile:** Known failure: yes · Re-runs: no · Full trace: yes, plus policy and tool schemas · Production: partly (an incident-management setting)

---

## My reflection

### What problem does it solve?
It makes failure diagnosis auditable.

### What I liked
- Every verdict comes with the violated rule and its evidence. Closest to how engineers debug: rules plus logs.
- The judge can overrule a violation that was fixed later. That one is a symptom, not the cause.
- It found that Who&When's label is sometimes not the real point of no return. "Root cause" depends on the definition.

### What I didn't like
- It needs good rules for each domain.
- Noisy or downstream violations can mislead the judge.
- Magentic-One is still only about 36%.

### Where it could improve
- It catches rules that were broken. It can't catch a rule that never existed. The hardest faults are often the missing rules.

### How they approached it
Software testing ideas (guards, assertions, test reports) applied to a finished run, then an LLM to interpret the report.

### My thoughts from practice
Tool outputs are long, messy JSON, so misreading them is no surprise. Don't let the LLM be the parser: validate tool output with code, like we validate API responses.

### Connections
- [CHIEF](chief.html): also separates cause from later symptoms.
- [Who&When](who-and-when.html): label quality.
- [MAST](mast.html): another failure taxonomy.
