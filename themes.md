---
title: Themes
nav_order: 4
---

# Themes

Papers grouped by the question they help answer. A paper can appear under more than one theme.

## Maps of the field
- [Trajectory Analysis Survey](papers/wang-trajectory-survey.html)
- [AgentOps Survey](papers/agentops-survey.html)

## Agents in production
How teams really build and run agents.
- [Measuring Agents in Production](papers/measuring-agents-in-production.html)

## Defining the problem and naming failures
- [Who&When](papers/who-and-when.html): which agent, which step
- [MAST](papers/mast.html): failure types for multi-agent teams
- [AgentDebug](papers/agentdebug.html): failure types inside one agent

## Finding which step caused a failure
Four families of methods, adapted from the Trajectory Analysis Survey.

| Family | Papers | Re-runs the agent? |
|---|---|---|
| 1. Count patterns across runs | [FAMAS](papers/famas.html) | Yes, many times |
| 2. Reason over the trace | [CHIEF](papers/chief.html), [AgentRx](papers/agentrx.html), [VerifyMAS](papers/verifymas.html) | No |
| 3. Change it and re-run | [DoVer](papers/dover.html), [AgentDebug](papers/agentdebug.html) | Yes, targeted |
| 4. Train a specialist | [AgenTracer](papers/agentracer.html) | Only to build training data |

## What must be recorded
- [TraceElephant](papers/traceelephant.html): full traces vs. outputs only
- [TelemetrySuffBench](papers/telemetrysuffbench.html): which fields matter

## Which runs to look at
- [Signals](papers/signals.html): cheap triage on every run
- [AgentDiagnose](papers/agentdiagnose.html): quality scores per run

## Evaluating agents without an answer key
- [AgentDiagnose](papers/agentdiagnose.html)
- *More to come.*

## Non-deterministic and flaky behavior
Same input, sometimes pass, sometimes fail.
- [An Empirical Analysis of Flaky Tests](papers/flaky-tests.html)

## Background (classic software engineering)
Not yet summarized here, but several agent methods build on them.
- Sigelman et al., *Dapper, a Large-Scale Distributed Systems Tracing Infrastructure*, Google, 2010. The basis of today's tracing tools.
- Jones, Harrold & Stasko, *Visualization of Test Information to Assist Fault Localization*, ICSE 2002. Spectrum-based fault localization, which FAMAS adapts.
