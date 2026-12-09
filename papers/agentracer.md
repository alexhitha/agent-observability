---
title: AgenTracer
parent: Papers
nav_order: 20
---

# AgenTracer: Who Is Inducing Failure in the LLM Agentic Systems?
{: .no_toc }

- **Authors:** Guibin Zhang, Junhao Wang, Junjie Chen, Wangchunshu Zhou, Kun Wang, Shuicheng Yan
- **Venue / Year:** ICLR 2026
- **Link:** [arXiv 2509.03312](https://arxiv.org/abs/2509.03312)
- **Status:** Read
- **Themes:** [Finding which step caused a failure](../themes.html#finding-which-step-caused-a-failure)

> **One-line takeaway:** Train a small specialist model on failures made to order: fix steps in failed runs, and break steps in good ones.

1. TOC
{:toc}

---

## The paper

### Problem
There are too few labeled failures to train a model that finds the failing step.

### Key idea
A data factory. **Counterfactual replay:** in failed runs, fix one step at a time and re-run; the earliest fix that succeeds is the label. **Fault injection:** in successful runs, break a step on purpose, and keep it only if the run then fails. Over 2,000 labeled failures. An 8B model is then trained with reinforcement learning, with partial credit for a step close to the right one.

### Key numbers
- Who&When hand-crafted subset: step accuracy 1.7% → 20.7% after training; agent 69.1%.
- Beats much larger general models, and its own teacher model.
- "Up to 18%" better is the best case. CHIEF later beat it.
- **Profile:** Known failure: yes · Re-runs: only to build training data · Full trace: yes · Production: no

---

## My reflection

### What problem does it solve?
The "too few labels" problem.

### What I liked
- Injected faults give perfect labels, because you know exactly which step you broke. Like mutation testing.
- A small self-hosted model: cheap at run time, and logs stay inside the company. Good for privacy and cost.
- Figure 4 shows a pattern I know well: the loudest error is rarely the root cause.

### What I didn't like
- Planted faults may not look like real ones. You can only inject the faults you imagine.
- GAIA tasks appear in both training data and the Who&When test set, which raises a leakage question.
- No limitations section.

### Where it could improve
- Test on real failures, not planted ones.

### How they approached it
Solve the data problem first, then train. Expensive to build (8 H100 GPUs), cheap to run.

### My thoughts from practice
The same fault injection could harden agents before launch, like chaos testing in operations. Prevention and diagnosis are both needed.

### Connections
- [AgentDebug](agentdebug.html): same counterfactual idea, without training.
- [CHIEF](chief.html): later beat it without training.
