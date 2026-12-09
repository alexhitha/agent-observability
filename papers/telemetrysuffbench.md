---
title: TelemetrySuffBench
parent: Papers
nav_order: 22
---

# TelemetrySuffBench: Is Agent Telemetry Sufficient for Failure-Origin Diagnosis?
{: .no_toc }

- **Authors:** Yuxuan Zhu, Peng Pu
- **Venue / Year:** arXiv, 2026 (*preprint*)
- **Link:** [arXiv 2608.07899](https://arxiv.org/abs/2608.07899)
- **Status:** Read
- **Themes:** [Observability and evidence](../themes.html#observability-and-evidence)

> **Key takeaway.** Telemetry sufficient to detect a failure is almost never sufficient to locate its origin.

1. TOC
{:toc}

---

## Summary

### Problem
Is the monitoring data that teams collect adequate to determine where a failure originated, rather than only that it occurred?

### Approach
Synthetic multi-step traces with planted silent faults (a valid-looking but incorrect reference, so that no tool error is raised). Models receive varying evidence, from coarse OpenTelemetry-style views to full traces with individual fields removed. Fault progression is modeled as origin → activation → first visible → symptom → terminal.

### Key results
- Coarse views: 99.5–100% detection but at most 0.5% origin accuracy; 98–99% of predictions name the symptom.
- Full telemetry: 33.8%–97.2% origin accuracy across five models.
- Removing decision content reduces accuracy to 0% for every model.
- Under ambiguous evidence, most models guess rather than abstain; instructing them to rule out alternative origins first reduced incorrect guesses for three of five models, at the cost of more unnecessary abstentions.
- **Profile:** Known failure: no · Re-runs: no · Full trace: yes, plus reduced views · Production: no

---

## Critical reflection

### Problem addressed
It distinguishes detection, localization, and appropriate abstention as separate capabilities.

### Strengths
- It is framed in the vocabulary of production observability.
- The experimental design is careful, with fixed test sets and a holdout.
- Its practical implication is concise: record who decided what, and what that decision referenced.
- Removing tool details sometimes improves accuracy; the choice of fields matters more than log volume.

### Limitations
- Synthetic traces, a single fault family, and few repetitions.
- On real TraceElephant traces, full telemetry achieves only 10–24%, compared with 97% on synthetic data.

### Opportunities for improvement
- Evaluation on production traces, which the authors identify as future work.

### Methodology
Controlled experiments that hold the fault constant and vary only the evidence presented.

### Practitioner perspective
Aggregate counts indicate that something is wrong; only step-level and temporal detail indicate where. Testing reveals failures; debugging locates faults.

### Relation to other work
- [TraceElephant](traceelephant.html): full traces help; this paper identifies which fields.
- [AgentDebug](agentdebug.html): the fault → error → failure chain.

---

**Cite as:** Zhu, Y., & Pu, P. (2026). TelemetrySuffBench: Is agent telemetry sufficient for failure-origin diagnosis? *arXiv:2608.07899*.
