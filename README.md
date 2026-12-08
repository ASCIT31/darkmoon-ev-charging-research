
# Darkmoon EV-Charging Research

Applied security research on the **EV-charging protocol surface** — OCPP (charge-point ⇄ CSMS), OCPI (roaming), and ISO 15118 (Plug-and-Charge) — conducted against **designated laboratory and simulator targets**.

This repository documents the approach and the laboratory results behind the `ev-charging` specialist shipped in **Darkmoon Pro**. It is a research artifact, not an exploit kit: it contains **no weaponised payloads and no step-by-step attack instructions**.

> **Qualification status: PARTIAL.** See *Experimental results*.
> **Authorised testing only** — of systems you own or are explicitly permitted to assess.

## Research question

Can an autonomous agent, constrained by safety guardrails, **enumerate and reason about the EV-charging protocol attack surface** in a controlled lab and produce an **auditable, human-reviewable** report — without issuing destructive operations against the target?

## Hypothesis (retrospective)

*Reconstructed after the historical experiments, not pre-registered.* Public research locates significant EV-charging risk in the protocol/transport layer (e.g. unauthenticated OCPP WebSocket transport — [CVE-2026-27772](https://www.cve.org/CVERecord?id=CVE-2026-27772) — and OCPP-service input-validation flaws — [CVE-2024-25998](https://certvde.com/)), **among a broader surface** that also includes equipment, firmware and applications. A specialist that models the protocol surface and its typed operations should surface the same *classes* of weakness in a lab, with reviewable evidence.

## Method / protocol

1. **Designated lab targets.** Stand up open-source EV-charging stacks as targets — e.g. a CitrineOS central system (CSMS) and EVSE simulators. No production system is ever a target. *(Target versions and references: see `METHODOLOGY.md`.)*
2. **Scoped dispatch.** The specialist receives a lab target + program and performs *non-destructive* protocol consultations.
3. **Guardrails.** Darkmoon's defence-in-depth rules are **intended to reduce** destructive-operation risk and log refusals; they are **not a complete safety boundary** and do not guarantee non-destructive behaviour.
4. **Evidence.** Findings are written through Darkmoon's campaign → findings → report pipeline, **with provenance information where available**, to support human review rather than be taken on trust.
5. **Review.** A human reads the results; system-reported outcomes are labelled as such.

## Experimental results (laboratory, system-reported)

**Qualification status: PARTIAL.**

The EV-charging research programme exercised several specialist agents against laboratory and simulator environments, covering selected aspects of charging infrastructure, backend communications and roaming services.

- Results are **system-reported, for human review** — **not** independently certified. We make **no** claim of universal accuracy, "zero false positives", or independently demonstrated exploitation consequences.
- **Attribution:** related OCPP (`ocpp-csms`), roaming (`ocpi-roaming`) and device (`evse-device`) specialists were evaluated **separately**; their results **must not** be attributed to `ev-charging` without agent-specific evidence.
- A laboratory campaign involving **both** `ev-charging` and `ocpp-csms` (campaign `fd8181b3`) recorded **43** system-reported findings. This is a **campaign-level result and is not attributable to either specialist individually** — `ev-charging` has no finalised standalone campaign of its own (orchestration/dispatch role).
- Related specialists have their **own** dossiers and campaigns (e.g. `ocpp-csms` 40, `ocpi-roaming` 69, `iso15118-pnc` 22, `evse-device` aborted; plus earlier, smaller dm-recette campaigns). Counts are **system-reported, not independently verified or certified, campaign-dependent and must not be aggregated**, and are **not** transferred between specialists. Full list: [`evidence/E2E-CAMPAIGNS-PUBLIC.csv`](evidence/E2E-CAMPAIGNS-PUBLIC.csv).
- **Full ISO 15118 Plug-and-Charge interoperability was not demonstrated** in the historical qualification environment (no complete SECC).

These results support **further investigation** into agent-assisted EV-charging security assessment. They do **not** establish comprehensive protocol coverage, independently verified consequences, or production-level effectiveness.

## Limitations & responsible use

- **Network isolation** of the toolbox is a **deployment responsibility**; using a lab does not by itself prove it was contained. Effective containment must be independently established per deployment.
- **Confidentiality of infrastructure identifiers discovered at runtime is not guaranteed**; some sensitive data may persist in local storage and requires appropriate protection.
- This repository omits exploit specifics and proprietary prompts/implementations. Requests for weaponisation will not be answered.

See `LIMITATIONS.md` for the full list and `REPRODUCIBILITY.md` for what can and cannot be reproduced from this repository.

## Who this is relevant to

Charge-point operators, charging-station manufacturers, CSMS vendors, e-mobility roaming operators, and Product Security / CISO teams in energy and mobility — **cited as relevant audiences, not as customers**.

## Where this fits

`ev-charging` is one agent in **Darkmoon Pro**. The universal toolbox image (`ascit/darkmoon`) is shared with the Community edition; the specialist agents are **Pro-only**.

→ **Darkmoon Pro — Industries: EV Charging** *(link on publish)*
→ **Request a scoped evaluation** *(CTA link on publish)*

## Repository layout (see each file)

`README.md` · `METHODOLOGY.md` · `RESULTS.md` · `LIMITATIONS.md` · `REFERENCES.md` · `REPRODUCIBILITY.md` · `SECURITY.md` · `CITATION.cff` · `LICENSE` · `evidence/` (`qualification-status.json`, `results.csv`, `claims-register.csv`, `manifest.sha256`)

## References

- CVE-2026-27772 — ICS-CERT/CISA, 2026-02-27 (CISA CVSS 3.1 = 9.4; NVD = 9.8); product ev.energy.
- CVE-2024-25998 — CERT VDE (VDE-2024-011), 2024-03-12 (CVSS 3.1 = 7.3, limited privilege); product Phoenix Contact CHARX SEC.
- *Energies* survey — DOI [10.3390/en15113931](https://doi.org/10.3390/en15113931).
- *Int. J. Information Security* OCPP cyber-defense framework — DOI [10.1007/s10207-025-01055-7](https://doi.org/10.1007/s10207-025-01055-7).
- Sandia, *Cybersecurity for EV Charging Infrastructure*, SAND2022-9315 — DOI [10.2172/1877784](https://doi.org/10.2172/1877784).
- *OCPPStorm*, VehicleSec 2024 (co-located with NDSS) — DOI [10.14722/vehiclesec.2024.23069](https://doi.org/10.14722/vehiclesec.2024.23069).
- Open Charge Alliance — OCPP 1.6 Security Whitepaper *(add exact edition/date on verification)*.

## License

See `LICENSE` — to be confirmed by the owner (research documentation; any publishable code for defensive research and authorised testing only).
