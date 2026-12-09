---
title: AgentOps Survey
parent: Papers
nav_order: 11
---

# A Survey on AgentOps: Categorization, Challenges, and Future Directions
{: .no_toc }

- **Authors:** Zexin Wang, Jingjing Li, Quan Zhou, Haotian Si, Yuanhao Liu, Jianhui Li, Gaogang Xie, Fei Sun, Dan Pei, Changhua Pei
- **Venue / Year:** arXiv, 2025 (*preprint*)
- **Link:** [arXiv 2508.02121](https://arxiv.org/abs/2508.02121)
- **Status:** Read
- **Themes:** [Maps of the field](../themes.html#maps-of-the-field)

> **One-line takeaway:** Run agents like any production system: monitor, detect, find the root cause, resolve, and don't blame the model too early.

1. TOC
{:toc}

---

## The paper

### Problem
Agent systems in production need operations, the way microservices do. What does that look like?

### Key idea
A four-stage AgentOps framework: monitoring, anomaly detection, root cause analysis, and resolution. Anomalies are intra-agent (reasoning, planning, action, memory) or inter-agent (communication, trust, termination). Root causes are tied to the team that owns them: system, model, or orchestration.

### Key numbers
- A survey: no experiments of its own.

---

## My reflection

### What problem does it solve?
It is the clearest bridge from operations practice (AIOps) to agents.

### What I liked
- Root causes tied to **team ownership**: system (SRE / DevOps), model (ML engineers), orchestration (agent developers: prompts, plans, rules). The authors call orchestration the least understood.
- Monitoring data from agents can be **unreliable**, because an LLM wrote part of it. You might blame a step based on a false claim, so you need a second source.
- One symptom rarely has one root cause. Don't blame the model too early.
- New metrics worth tracking: tokens and cost per task, steps per task.

### What I didn't like
- A survey and a preprint, with no experiments. Its value is the framework.

### Where it could improve
- *To add.*

### How they approached it
They borrowed the structure of AIOps (operations for microservices) and mapped agent problems onto it.

### My thoughts from practice
- The four stages are how production incidents are actually run.
- Boring guards prevent many failures. In the paper's auction example, the agent's bid jumps from 125 to 10,000. A simple maximum-bid limit would have stopped it.
- "Completed" is not "correct." A fault can exist in the design before the first run; runtime traces show only its effects.
- Fixes can have side effects: a repair can break something else.

### Connections
- [AgentDebug](agentdebug.html): intra-agent errors in detail.
- [MAST](mast.html): inter-agent failures in detail.
- [DoVer](dover.html): checkpoints and rollback; also says one-step blame is often ill-posed.
