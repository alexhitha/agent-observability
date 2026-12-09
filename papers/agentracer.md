---
title: AgenTracer
parent: Papers
nav_order: 20
---

# AgenTracer: Who Is Inducing Failure in the LLM Agentic Systems?
{: .no_toc }

- **Authors:** Guibin Zhang, Junhao Wang, Junjie Chen, Wangchunshu Zhou, Kun Wang, Shuicheng Yan
- **Venue / Year:** International Conference on Learning Representations (ICLR), 2026
- **Link:** [arXiv 2509.03312](https://arxiv.org/abs/2509.03312)
- **Status:** Read
- **Themes:** [Failure attribution methods](../themes.html#failure-attribution-methods)

> **Key takeaway.** A small specialist model is trained on synthetically produced failures: corrections applied to failed runs and faults injected into successful ones.

1. TOC
{:toc}

---

## Summary

### Problem
Labeled failure data are too scarce to train a model for step-level attribution.

### Approach
A data-generation pipeline. *Counterfactual replay:* in failed runs, each step is corrected in turn and the run re-executed; the earliest successful correction provides the label. *Fault injection:* in successful runs, a step is deliberately corrupted and retained only if the run then fails. This yields over 2,000 labeled failures, on which an 8B-parameter model is trained with reinforcement learning, with partial credit for predictions near the correct step.

### Key results
- Who&When, hand-crafted subset: step accuracy of the base model (Qwen3-8B) rises from 1.7% to 20.7% after training, compared with 17.2% for Claude-Sonnet-4; agent accuracy 69.1%.
- Algorithm-generated subset: 42.9% step accuracy vs. 40.7% for Claude.
- Outperforms substantially larger general-purpose models, including its own teacher model, though at the step level the margin over Claude is only 2–4 points.
- The reported "up to 18%" improvement is a best case; CHIEF subsequently surpassed it.
- **Profile:** Known failure: yes · Re-runs: only to build training data · Full trace: yes · Production: no

---

## Critical reflection

### Problem addressed
It addresses the scarcity of labeled failures.

### Strengths
- Injected faults provide exact labels, since the corrupted step is known, analogous to mutation testing.
- A small self-hosted model is inexpensive at inference time and keeps logs within the organization, which matters for privacy and cost.
- Figure 4 illustrates a pattern familiar from incident response: the most conspicuous error is rarely the root cause.

### Limitations
- Injected faults may not resemble naturally occurring ones; only faults that can be anticipated can be injected.
- GAIA tasks appear in both the training data and the Who&When test set, which raises a leakage concern.
- The paper contains no limitations section.

### Opportunities for improvement
- Evaluation on naturally occurring rather than injected failures.

### Methodology
The data problem is solved first, then the model is trained; construction is expensive (8 H100 GPUs), inference is cheap.

### Practitioner perspective
The same fault-injection pipeline could be used to harden agents before deployment, analogous to chaos engineering in operations. Prevention and diagnosis are complementary.

### Relation to other work
- [AgentDebug](agentdebug.html): the same counterfactual principle without training.
- [CHIEF](chief.html): later exceeded it without training.

---

**Cite as:** Zhang, G., Wang, J., Chen, J., Zhou, W., Wang, K., & Yan, S. (2026). AgenTracer: Who is inducing failure in the LLM agentic systems? In *Proceedings of the International Conference on Learning Representations (ICLR)*. arXiv:2509.03312.
