---
title: VerifyMAS
parent: Papers
nav_order: 1
---

# VerifyMAS: Hypothesis Verification for Failure Attribution in LLM-based Multi-Agent Systems
{: .no_toc }

- **Authors:** Hezhe Qiao, Hanghang Tong, Ee-Peng Lim, Bing Liu, Guansong Pang
- **Venue / Year:** NeurIPS 2026
- **Link:** [arXiv 2605.17467](https://arxiv.org/abs/2605.17467) · [Code](https://github.com/mala-lab/VerifyMAS)
- **Status:** Read (main paper and Appendices A–D)
- **Themes:** [Failure attribution methods](../themes.html#failure-attribution-methods)

> **Key takeaway.** Checking error types one at a time against the whole trajectory finds more errors than predicting agent and error together, but the gains come almost entirely from recall: precision falls, and the method flags far more errors than actually occurred.

1. TOC
{:toc}

---

## Summary

### Problem
Given a multi-agent run that is already known to have failed, identify which agent(s) caused the failure and which error type(s) occurred, using the 14 MAST failure modes. A run may have several (agent, error) pairs. The method does not localize the failing step.

The authors argue that prior methods have two weaknesses:
1. **Direct prediction** of agent–error pairs faces a large combinatorial search space and rarely grounds its labels in evidence.
2. **Agent-first** methods inspect each agent's log separately, which misses *global* errors that appear only across agents or steps.

### Approach
An *error-first* design in two stages, framed as natural language inference (NLI):
1. **Verify error types.** Each error type becomes a hypothesis sentence ("An agent deviated from the specified task requirements"). An LLM reads the full trajectory and labels each hypothesis *entail*, *neutral* or *contradict*. The neutral label lets it express that the evidence is insufficient.
2. **Localize agents.** Only for entailed hypotheses, the model selects the responsible agent(s) from that run's agents.

It runs zero-shot on any LLM, or as a fine-tuned Qwen 7B/8B verifier.
- **Positive training examples** come from human annotations.
- **"Contradict" examples** come from a keyword table of counter-evidence cues.
- **"Neutral" examples** come from a table of semantically similar error types.

### Key results
- **Benchmarks:** Aegis-Bench (in-distribution), Who&When (out-of-distribution) and, in the appendix only, TRAIL. **Models:** 8 backbones (Qwen, GPT-4o-mini, GPT-4.1, Gemini 2.5).
- **Error-type F1 improves by about 8 to 20 points** across backbones.
- **Pair F1 stays low:** about 5–8% zero-shot and at most about 12% after fine-tuning.
- **Agent-level F1 often drops** on Who&When: by up to 14 points.
- **The ablation favors error-first over agent-first:** average 18.8 vs. 12–14.
- **Unseen error types** can be handled by describing them in text.
- **Appendix C.5, precision and recall:** recall rises sharply while precision falls. For example, GPT-4o-mini at the error level on Aegis-Bench goes from 14% to 86% recall and from 23% to 17% precision.
- **Appendix C.3:** with three coarse categories instead of 14 types, error F1 reaches 68–73%. The model locates the general class of failure but confuses neighboring subtypes.
- **Profile:** Known failure: yes · Re-runs: no · Full trace: yes · Production: no

---

## Critical reflection

### Problem addressed
Global, cross-agent errors are a real blind spot of methods that inspect one agent at a time, and the error-first reformulation is a clean idea. Like most attribution work, however, the task assumes a failure has already been confirmed.

### Strengths
- **A simple, model-agnostic reformulation** that improves every backbone tested, open and proprietary.
- **The three-way label is a principled design choice.** A "neutral" option lets the verifier abstain when evidence is weak, rather than forcing a yes or no.
- **Broad evaluation:** zero-shot and fine-tuned settings, an ablation of error-first vs. agent-first, held-out error types, and an independent dataset (TRAIL).

### Limitations
- **F1 hides an over-prediction problem.** The precision and recall tables (Appendix C.5) show that the gains come from recall: the method flags many more errors than exist, and most of its positive labels are wrong. The showcase case study (Appendix A) likewise predicts three correct error types and two spurious ones.
- **The hypotheses are a fixed checklist.** The same 14 hypotheses are tested on every run, one full-trajectory LLM call each. A plain per-error checklist performs nearly as well (Appendix C.2), so most of the benefit comes from enumerating error types, not from the hypothesis framing.
- **Labels are partly synthetic or machine-made:**
  - "Contradict" examples rely on keyword cues. For example, the word "verified" counts as evidence that verification happened.
  - The fine-tuning mix is 53% positive, whereas only about one in five hypotheses is true at test time.
  - Who&When and TRAIL error types were mapped from free text by an LLM.
  - The near-uniform error distribution in Aegis suggests injected rather than naturally occurring failures.
- **The baselines omit the strongest attribution methods,** such as [CHIEF](chief.html), [AgentRx](agentrx.html), [FAMAS](famas.html) and [DoVer](dover.html).
- **No step-level score is reported,** although Who&When provides step labels.
- **Fine-tuning truncates inputs** at 8,192 tokens, which limits the "full trajectory" claim for long runs.
- **No variance or significance tests are reported,** and the limitations section is one sentence.

### Opportunities for improvement
- **Report precision and recall in the main results,** and calibrate the decision threshold to the realistic base rate of each error type.
- **Use human-verified negative examples** instead of keyword cues.
- **Evaluate against the strongest attribution baselines** on Who&When at the step level, for direct comparison.
- **Measure the false-alarm rate on successful runs,** not only on known failures.
- **Reduce cost** by pruning or ordering hypotheses before verifying each one against the full trajectory.

### Methodology
- **Clean experimental design:** one reformulation, applied to many backbones, with ablations that isolate error-first from agent-first ordering.
- **The appendix is essential reading.** The precision and recall tables and the coarse-category results change how the main results should be interpreted.
- **Lesson for evaluating attribution methods:** report precision and recall separately, because F1 can rise even as the method produces more false positives.

### Practitioner perspective
- **Precision matters as much as recall** for a diagnostic tool. Each false positive costs an engineer time, and a tool that flags most hypotheses on every run quickly loses trust (alert fatigue).
- **Claims in logs are not evidence of actions.** An agent that writes "verified" may not have verified anything, so keyword cues are weak ground truth.

### Relation to other work
- [MAST](mast.html): the source of the 14 error types.
- [Who&When](who-and-when.html): one of the two main benchmarks, used here only at the agent and error-type level.
- [DoVer](dover.html): also frames attribution as hypothesis testing, but confirms hypotheses by re-execution rather than by reading the trajectory.
- [AgentRx](agentrx.html): also checks a trajectory against explicit criteria, with evidence.
- [AgentDiagnose](agentdiagnose.html): LLM judges without an answer key face the same precision question.

---

**Cite as:** Qiao, H., Tong, H., Lim, E.-P., Liu, B., & Pang, G. (2026). VerifyMAS: Hypothesis verification for failure attribution in LLM-based multi-agent systems. In *Advances in Neural Information Processing Systems (NeurIPS)*. arXiv:2605.17467.
