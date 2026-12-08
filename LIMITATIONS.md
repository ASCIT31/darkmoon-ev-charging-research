# Limitations

- **Qualification is PARTIAL** for `ev-charging`; it has no standalone findings export (orchestration/dispatch role).
- Results are **system-reported** on **open-source simulators**, not independently verified or certified.
- **No attribution transfer**: results of `ocpp-csms`/`ocpi-roaming`/`evse-device`/`iso15118-pnc` are their own, not `ev-charging`'s.
- **Full ISO 15118 Plug-and-Charge interoperability not demonstrated** (no complete SECC).
- **Network isolation** is a deployment responsibility; using a lab does not prove containment.
- **Confidentiality** of runtime-discovered infrastructure identifiers is not guaranteed; some data persists in local storage.
- Guardrails are **defence-in-depth**, not a complete safety boundary; non-destructive behaviour is not guaranteed.
- No weaponised payloads, no proprietary prompts, no Pro-only implementation detail are published here.
