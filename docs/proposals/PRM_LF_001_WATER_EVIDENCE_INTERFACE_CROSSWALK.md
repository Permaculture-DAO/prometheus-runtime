---
source_id: PRM-LF-001-RUNTIME
version: 0.1.0-rc.1
date: 2026-12-09
status: PROPOSED_DOCS_ONLY
canonical: false
source_blob_git_sha1: 2394fb3630149386db4f23acf4e2ccd63301c98b
---

# Living Foundations — water evidence interface crosswalk

Reference [PRM-LF-001](https://github.com/Permaculture-DAO/prometheus-canon/blob/7ec176ddb6ae3ff73e2c662a7f4be2fd39f65d02/governance/proposals/PRM-LF-001_LIVING_FOUNDATIONS_RESEARCH_ANNEX_v0_1.md) and [draft canon PR #35](https://github.com/Permaculture-DAO/prometheus-canon/pull/35). This is a downstream design note, not a controlling source, new interface, implementation or deployment. Existing S3 data contracts and S5 normalization/QA remain authoritative within runtime scope subject to the signed Canon and applicable controls. Do not assume the proposed Source Root v2 is adopted.

## Minimal future mapping (review required)
- Reuse the existing sensor event and evidence object identities, timestamps, location/site scope, unit, method/version, instrument/calibration, provenance, rights, QA disposition and raw reference; do not introduce a parallel identity or storage system.
- Candidate observations: precipitation (mm), irrigation volume (m3), soil moisture (m3/m3 with depth), infiltration (mm/h), crop yield (kg/ha), EC (dS/m), pH, defined ET and storage/flow components. Record spatial and temporal control volume and method context. Map units and event identities against actual contracts before coding; no schema compatibility claim.
- Maintain separate observation, derived metric, model result and review disposition. For any future yield-per-water ratio, identify denominator and aggregation period; unknown/zero denominator is undefined, not favorable zero. Store missing components and balance residual explicitly; no invented completeness.
- Local knowledge observations retain separate provenance and consent. No sensitive personal/health data. Vendor source is an external research reference, not a sensor observation. Holochain provenance/validation, where later approved, cannot establish causal truth, legal rights, or monetary value.

## Candidate synthetic tests (not executed)
| Test | Expected decision |
|---|---|
| valid synthetic observation with allowed unit and declared period | preserve TEST label; never establish field validity |
| missing calibration/method/rights/baseline | flag, reject or HOLD under governing contract, never promote |
| inconsistent units, depth, time, spatial area | reject comparison or quarantine |
| duplicate or overlapping observation | detect/quarantine according to existing identity controls; no claim of universal prevention |
| missing or zero denominator | derived result UNKNOWN/undefined |
| water-balance residual exceeds predeclared method tolerance or components absent | review required; no invented value |
| vendor claim, heuristic or model presented as observation | reject misclassification |
| unreviewed causality, downstream/rebound unknown | no ecological or catchment improvement claim |
| unapproved live record, Holochain commit, health or capital claim | HOLD; do not execute |

Acceptance before code: current schema inspection, existing S3/S5 compatibility, independent method and security review, approved isolated synthetic scope, no changes to current accepted tests or receipts, documented comparison with simpler alternatives. This draft does not permit live TTN, manual field uploads, real lab results, production commits, endpoints, deployments or signed runtime release changes.
