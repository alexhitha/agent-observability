---
title: Themes
nav_order: 4
---

# Themes

A synthesis of the literature by research question. Each section summarizes where the papers agree, where they differ, and what remains open. A paper may appear under more than one theme.

1. TOC
{:toc}

---

## Surveys

Two surveys frame the field from complementary directions. The [Trajectory Analysis Survey](papers/wang-trajectory-survey.html) takes a software engineering view: it reviews 55 papers and organizes failure attribution into four method families, the classification adopted below. The [AgentOps Survey](papers/agentops-survey.html) takes an operations view, mapping agents onto the monitoring, detection, root cause analysis, and resolution stages of AIOps. Both conclude that attribution remains unreliable, and both caution that agent logs, partly written by an LLM, cannot be taken at face value.

## Agents in production

Empirical evidence on production agents is scarce. [Measuring Agents in Production](papers/measuring-agents-in-production.html) reports that teams favor controllability over capability: predefined workflows, short step budgets, off-the-shelf models, and evaluation that relies mostly on human judgment. Reliability is the leading challenge. Because production traces contain customer and business data, almost all diagnostic methods below are evaluated on public benchmarks instead, which leaves their production applicability largely untested.

## Problem formulation and failure taxonomies

[Who&When](papers/who-and-when.html) formalized failure attribution as identifying the agent and step of the *decisive error*, the error whose correction would have produced success. Two taxonomies classify failures at different levels: [MAST](papers/mast.html) at the level of the multi-agent team (system design, inter-agent misalignment, task verification), and [AgentDebug](papers/agentdebug.html) at the level of a single agent's reasoning (memory, reflection, planning, action, system). [AgentFail](papers/agentfail.html) goes a level deeper, classifying root causes rather than symptoms and linking each to a repair; it finds that identifying the cause is a semantic reasoning task, not only a matter of location. A recurring critique, made most directly by [DoVer](papers/dover.html), is that the single-decisive-step formulation is often ill-posed, since several distinct corrections can each repair the same failure. Label quality in Who&When is questioned by both DoVer and [AgentRx](papers/agentrx.html).

## Failure attribution methods

Methods fall into four families, adapted from the Trajectory Analysis Survey.

| Family | Papers | Re-executes the agent? | Main trade-off |
|---|---|---|---|
| 1. Count patterns across runs | [FAMAS](papers/famas.html) | Yes, many times | Statistical evidence, but costly replay |
| 2. Reason over the trace | [CHIEF](papers/chief.html), [AgentRx](papers/agentrx.html), [VerifyMAS](papers/verifymas.html) | No | No replay, but no proof by execution |
| 3. Intervene and re-run | [DoVer](papers/dover.html), [AgentDebug](papers/agentdebug.html) | Yes, targeted | Proof by execution, but unsafe with side effects |
| 4. Train a specialist | [AgenTracer](papers/agentracer.html) | Only to build training data | Cheap inference, but synthetic training faults |

Results from different papers use different setups, so the most reliable comparison comes from a single table. In CHIEF's Table 1 (Who&When, algorithm-generated subset, with the ground-truth answer available), step-level accuracy is 19.1% for random guessing, 13.5% for prompting an LLM with the whole log at once, 23.8% for FAMAS, 42.9% for AgenTracer, and 52.0% for CHIEF. On the harder hand-crafted subset, every method remains below about 41%, with FAMAS strongest there. Progress is real, but even the best method misses the faulty step about half the time. Two observations cut across the families. First, separating the root cause from errors that merely propagate from it is the central difficulty; CHIEF and AgentRx address it explicitly. Second, every method assumes that the failure is already known, and none has been evaluated on production agents, where re-execution may repeat real-world actions and no ground-truth answer exists.

## Observability and evidence

A distinct line of work asks what must be recorded for diagnosis to be possible at all. [TraceElephant](papers/traceelephant.html) shows that full traces (inputs, prompts, tool calls) nearly double step-level accuracy compared with outputs alone, which suggests that part of Who&When's difficulty is missing information. [TelemetrySuffBench](papers/telemetrysuffbench.html) shows that coarse telemetry detects failures almost perfectly but locates their origin almost never, and that removing the record of who decided what eliminates localization entirely. Together they suggest that observability for agents is a design decision: the right fields matter more than the volume of logs.

## Production triage and evaluation

Where every run cannot be reviewed, triage decides which runs receive attention. [Signals](papers/signals.html) computes inexpensive indicators without LLM calls to flag runs for review, and [AgentDiagnose](papers/agentdiagnose.html) scores agent competencies with an LLM judge, without a reference answer. These approaches suggest a tiered design, with inexpensive signals on every run and costlier judgment on flagged runs. Both operate within single runs and are validated on benchmark or simulated data; patterns visible only across many runs remain largely unaddressed.

## Non-determinism and flaky behavior

The same task may succeed on one execution and fail on the next. Notes in this theme concern non-deterministic behavior in software and agent systems.

- [An Empirical Analysis of Flaky Tests](papers/flaky-tests.html)

*Synthesis to follow.*

## Background (classic software engineering)

- Sigelman et al. (2010), *Dapper*: request tracing across distributed services, the basis of current tracing tools.
- Jones, Harrold & Stasko (2002): spectrum-based fault localization, which [FAMAS](papers/famas.html) adapts.

Full citations are on the [References](references.html) page.
