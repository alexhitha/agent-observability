---
title: Trajectory Analysis Survey
parent: Papers
nav_order: 10
---

# A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement
{: .no_toc }

- **Authors:** Junjie Wang, Yawen Wang, Mengzhuo Chen, Xiaofei Xie, Chunyang Chen, Fangwen Mu, Zhe Liu, Qing Wang
- **Venue / Year:** IEEE Transactions on Software Engineering, 2026
- **Link:** [DOI](https://doi.org/10.1109/TSE.2026.3717765)
- **Status:** Read
- **Themes:** [Surveys](../themes.html#surveys)

> **Key takeaway.** Agent trajectories are harder to debug than conventional program executions, step-level attribution remains weak, and the authors call for software engineering expertise in fault localization.

1. TOC
{:toc}

---

## Summary

### Problem
How can the execution trajectories of LLM agents be analyzed to attribute failures and improve agent behavior?

### Approach
A structured review of 55 papers published between early 2025 and April 2026, organized along five dimensions: failure taxonomy, failure attribution, system enhancement, monitoring tools, and datasets and benchmarks. Attribution methods are grouped into four families: pattern analysis, LLM reasoning, model fine-tuning, and dynamic runtime methods.

### Key results
- 55 papers reviewed across 5 dimensions.
- 4 families of attribution methods identified.
- Step-level attribution accuracy remains limited across the literature.
- Benchmarks are too similar to one another, and the field is shifting toward full observability (complete traces).
- Who&When is used by almost all attribution studies.
- Enhancement techniques mostly consume raw traces; among attribution outputs, the root cause is used most, the faulty step rarely, and the responsible agent never.

---

## Critical reflection

### Problem addressed
The survey consolidates a rapidly growing and fragmented literature into a single taxonomy, which makes methods with very different mechanisms comparable.

### Strengths
- The four-family classification provides a useful comparative frame; this site adopts it.
- It articulates clearly why agents resist conventional debugging: executions are not repeatable, logs are natural-language conversations, breakpoints and deterministic replay are often unavailable, and errors propagate silently.
- It explicitly invites software engineering researchers to contribute fault-localization expertise.

### Limitations
- **The introduction overstates novelty.** It presents four gaps that make agents a new kind of software, but each has a counterpart in conventional systems: (1) *logs are natural language*: conventional logs are often sentences too, though written by developers in advance rather than generated at runtime; (2) *failures occur inside the agent's reasoning*: conventional software also fails silently (an HTTP 200 response with a wrong price); (3) *repairs are system-level rather than line-level*: conventional failures also arise from combinations of code, data, configuration, and timing; (4) *the goal shifts from stability to capability*: conventional software must also handle unexpected input. Section 5.3 (Table 7) is more measured, describing agents as conventional problems under harder conditions. The differences are of degree rather than kind.
- What survives this critique: an agent's explanation of its own decision cannot be verified against readable logic; runtime-generated text defeats template-based log analysis; and an agent, unlike a form, cannot simply reject input outside its specification.
- **Known outcomes are assumed.** Attribution is defined over a task outcome Ω(T) ∈ {0, 1}, so every method starts from a known failure. Section 6.2.3 acknowledges reliance on task-specific oracles only for open-ended tasks.
- **Outcomes are treated as binary,** although tasks may succeed partially or succeed while violating constraints (p. 19).
- **Execution is modeled as sequential.** Parallel multi-agent and multi-step execution is not addressed.
- **Agents are treated as wholly LLM-driven,** whereas production agents are often hybrid, with deterministic rules handling most inputs and an LLM handling the rest.
- Reported step-level accuracies (roughly 25–52%) remain too low for practical use.

### Opportunities for improvement
- The authors' own future directions (p. 18): open standards for trajectory data, online (real-time) attribution, and real-world benchmarks.
- Coverage of parallel execution and of hybrid rule-plus-LLM architectures.
- Fault localization research typically targets code lines and assumes a single fault, whereas real failures are often combinations; multiple-fault localization deserves more attention in the agent setting.

### Methodology
A literature review organized by analytic dimension rather than by individual paper. A useful reading lesson: the introduction argues for novelty, while the discussion (Section 5.3) concedes more. Comparing the two is instructive.

### Practitioner perspective
Each obstacle the authors list (non-repeatable executions, errors that surface far from their origin) also characterizes large distributed systems; the distinction between the faulty step and the root cause is the familiar distinction between symptom and cause. The authors' observation that developers hold richer execution information than any log (p. 18) matches practice: engineers close to the system remain essential for difficult problems. The practitioner tools surveyed (for example, Arize Phoenix) do not come from research publications, which illustrates the gap between research and practice.

### Relation to other work
- [AgentOps Survey](agentops-survey.html): the same domain viewed from operations practice.
- [CHIEF](chief.html) and [TraceElephant](traceelephant.html): from the same research group.

---

**Cite as:** Wang, J., Wang, Y., Chen, M., et al. (2026). A survey for LLM agent trajectory analysis: From failure attribution to enhancement. *IEEE Transactions on Software Engineering*. https://doi.org/10.1109/TSE.2026.3717765
