# Methodology

> Hypothesis is **retrospective** (reconstructed after the historical experiments, not pre-registered).

## Targets (laboratory / simulator only)
- Open-source CSMS: **CitrineOS** (central system).
- EVSE simulators (open-source) for charge-point behaviour.
- An intentionally-leaky OCPI target for roaming scenarios.

*Exact image tags / commit references to be pinned here before publication (TODO).*

## Procedure
1. Stand up target on a designated lab network (no production target, ever).
2. Dispatch the relevant specialist with a lab target + program.
3. Specialist performs **non-destructive** protocol consultations (OCPP/OCPI/ISO 15118).
4. Findings written through Darkmoon's campaign→findings→report pipeline, with provenance where available.
5. Human review; system-reported outcomes labelled as such.

## PASS / FAIL criteria (what counts as a result)
- **PASS (functional)**: the specialist dispatched, enumerated the surface, and produced a structured, reviewable report without issuing a destructive operation.
- **FINDING (system-reported)**: a candidate issue recorded with provenance, pending human confirmation.
- **FAIL**: dispatch error, guardrail bypass, or destructive operation reaching the target.
- **NOT DEMONSTRATED**: capability the lab did not exercise (e.g. full ISO 15118 Plug-and-Charge interop — no complete SECC).

## What this methodology does NOT establish
Independently verified exploitation consequences, comprehensive protocol coverage, production-level effectiveness, or network isolation of the deployment.
