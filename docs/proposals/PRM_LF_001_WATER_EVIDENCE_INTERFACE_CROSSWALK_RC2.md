---
source_id: PRM-LF-001-RUNTIME
version: 0.1.0-rc.2
date: 2026-12-09
status: PROPOSED_DOCS_ONLY
canonical: false
predecessor_commit: d83b8c81ef58dc45f56ebb363a8e93544d2e17ff
predecessor_blob: 495ef495e000fa4e40febe4fb96a6336cf8965c1
research_source_commit: ab1efe3b41e3c659cc94538e06cdea1200659bdf
research_source_blob: 3414886cfce9a7b13b5bf62efe6c42fb1d0ef932
runtime_inspection_base: 1be0f20a60cf3934245d1bc76f410683c709404f
implementation: HOLD
---

# Living Foundations — RC2 reuse-first evidence crosswalk

Successor candidate within PR #41. RC1 remains preserved as historical evidence. Read the [RC2 research profile](https://github.com/Permaculture-DAO/prometheus-canon/blob/ab1efe3b41e3c659cc94538e06cdea1200659bdf/governance/proposals/PRM-LF-001_LIVING_FOUNDATIONS_RESEARCH_ANNEX_v0_1_RC2.md). This is a design-only refinement of F06–F08, not a contract change, adapter, production data path, or source of authority. Existing schemas and identity algorithms are unchanged. Any implementation needs separately authorized scope, competent owners and existing gates.

## 1. Namespace and authority (F08)

ARCH:S0–S1 = site/OHE and intervention context, not Runtime S0 freeze/rotate or S2 publication hygiene. ARCH:S2–S3 = observation/evidence context; RUNTIME:S3 contracts, RUNTIME:S4 gated synthetic ingestion, RUNTIME:S5 normalization/QA and RUNTIME:S6 synthetic batch packaging are supporting mechanics. ARCH:S4 = MRV/admissibility; no Runtime stage PASS confers that authority. ARCH:S5–S9 analysis, maturity, aggregation, law and capital have no LF Runtime-stage equivalent. Runtime S1 is outside the evidenced LF binding. Do not equate stages by their number. Signed Genesis v1.1.2 remains controlling; Source Root v2 unadopted in this scope. Scope and authority are required alongside namespace.

## 2. Existing carrier mapping (F06)

| Requirement | Existing carrier at pinned base | Proposed binding / limit |
|---|---|---|
| Digital event and acquisition | sensor.event.event_id, source_system, source_event_id, device_id, sensor_id; observation.observation_uid, observer_or_instrument_uid, raw_evidence_refs | Reference exact source/sample acquisition and immutable raw bytes with provenance; no inference that event identity equals physical identity. |
| Place and hydrological control volume | observation.subject_uid, place_context_version, system_boundary_version, optional location_ref | Resolve exact versioned geometry/context reference with footprint, CRS/datum, vertical boundary, strata, control/wetted area and scope. Geometry authority remains HOLD pending Atlas/Bridge owner decision; no local substitute. |
| Management state | observation.management_state_version (required) | Resolve exact relevant intervention/context version, changes and comparators; no implicit defaults. |
| Time | event.observed_at, received_at; observation.observed_at | Explicit acquisition/reporting interval or point support, clock/offset and as-of; normalized UTC comparison without modifying native hash preimage. |
| Quantity, basis, units | event.normalized measurement_type/value/unit; device sensor registry | Rainfall and soil moisture names exist; other H2 quantities not automatically admissible through free strings. Method-qualified conversion, area and depth required; registry category, source and unit gaps remain HOLD. No added enum. |
| Method/calibration | event.decoder_id/version, method_version; observation.method_uid; package.method_refs; device calibration_status | Resolve exact method, calibration artifact, instrument binding, validity at sampling and justified exemption if applicable. Status alone insufficient. |
| Rights and review | competent external decision and existing evidence/review references | Exact subject, purpose, scope, validity and authority; permission/access not inferred from a hash, registry label or location policy. Existing C-05/CW-05/CW-06 and privacy gates HOLD. |
| Raw/derived lineage | event.raw_payload_sha256 and storage refs; observation.raw_evidence_refs, source_class; package observation_refs, method_refs, raw_data_hashes, transformed_data_hashes | Identify hash subject, bytes or serialization, source vs normalized vs derived material. Flat arrays and mutable locators insufficient by themselves. |
| Hydrological methods | research profile RC2 sections 2–4 | Bind each balance term, endpoint, period, uncertainty, source, derived-parent relation and measured/modelled/assumed-zero/residual/UNKNOWN status; no derived residual as independent closure test. |

Reuse existing method/evidence dossier references for the above context; no new authoritative registry, schema or evidence type. A TEST dossier is a documented, immutable referenced bundle, not a new wire contract. Where the existing package contract applies, bind the bundle through existing observation/method references and the appropriately typed digest among transformed hashes, preserving raw evidence separately. Exact resolvable bytes, version, rights, reviewer and subject bindings must be demonstrated, not presumed; the package route's current shape/claim checks do not prove this. Only previously authorized claim UIDs if a later separate test requires them; no POST in this milestone. Missing required reference -> HOLD/exclude affected contribution with explicit reason. Use no untyped metadata shortcut to imply validation. Do not force unsupported quantities into native sensor categories; defer any contract change unless reuse demonstrably fails and is separately authorized.

## 3. Lineage, overlap and replay (F07)

Native event ID remains unchanged: hash source system, source event ID, device, sensor, literal observed_at, raw payload hash, decoder ID and version in existing order. It does not bind all normalized output or receipt fields. Preserve raw-byte, normalized-content, event-ID, receipt and batch digest boundaries. A decoder change or different timestamp spelling can create a different ID for the same acquisition; equal ID or equal bytes alone are not proof of sameness or sufficient scope. An authenticated acquisition binding is required before using observation_uid as physical identity. Preserve independent colocated observations and both records in a conflict. Record decoder/method revisions and their parent acquisitions. Retries with matching acquisition/content contribute once; conflicting output under unchanged binding fails closed.

Aggregate only contributions to the same defined estimand/component/purpose with compatible units and scope; qualify point/interval semantics, half-open UTC intervals for interval measures, footprint/CRS/area and vertical strata, parent/constituent selectors and method assignment. Overlap or ancestry blocks naive sum; use review, justified disjoint partition or exclusion from the total. Do not conflate replicate observations with additive quantities. Unresolved joins stay separate and out of totals at risk of double counting. No inference of cross-batch or transactional uniqueness.

Future isolated replay at fixed as-of and exact versions must resolve source/dossier references, recompute existing event and batch commitments, derived counts, event-ID list digest, per-event digests and raw/dossier hashes against accessible inputs; preserve ordered evidence, total-order unordered contributions independently of input permutation, distinguish missing from conflict and verify chronology under declared clock basis. Existing S6 verifier checks outer batch hash, simulated reference and count; it does not independently reconstruct the entire referenced evidence set. Historical S6 outcomes stand within their original scope; future acceptance requires its own tests. No production or cross-restart acceptance.

## 4. Synthetic fixture design (N01–N09, NOT RUN)

Seed E = pinned TTN normalized synthetic event at the inspected base. Test copies only after separate authorization. Proposed targets, not observed results.

| Group | Proposed variation | Acceptance target |
|---|---|---|
| N01 | Extra normalized.depth_cm; separately authoritative_for_mrv=true | Existing closed schema rejects; valid E keeps flag false, depth in referenced dossier. |
| N02 | Unlisted irrigation_volume sensor kind; incompatible percent/VWC or EC/pH; valid equivalent volumetric units | Registry rejects unlisted kind; exclude incompatible quantities; 21.5 percent_vwc equals 0.215 m3/m3 only with matching basis/depth. |
| N03 | Missing location/interval/management version; expired calibration; missing rights or changed method bytes | Specific HOLD/exclusion, preserve raw evidence; valid control resolves all required bindings. Add independent-vs-residual closure and missing-area cases. |
| N04 | Repeat E; vary receipt time; alter normalized content under unchanged acquisition/decoder/method binding | One contribution for verified retry; preserve receipt history; conflicting output fails closed. |
| N05 | Re-decode same acquisition; equivalent UTC instants with different spelling; remove stable binding | Native IDs may differ; one contribution only if verified join; unresolved join HOLD. |
| N06 | Same additive component/stratum with overlapping footprints/intervals; aggregate plus constituent | No naive sum; explain overlap/ancestry; known disjoint controls only; missing CRS/depth HOLD. |
| N07 | Identical time/payload digest for distinct trusted acquisitions; unbound apparent matches | Preserve independent observations; apply method-level replicate rules; no heuristic identity merge. |
| N08 | Alter event_ids_sha256, recompute only outer hashes; substitute event bytes behind ref; permute valid unordered contributions | Future verifier rejects inconsistent inner derivations; valid permutations yield deterministic bytes/reasons at fixed as-of. |
| N09 | Bare S4 or RUNTIME:S6 PASS presented as ARCH:S4 admission | Wrong/ambiguous namespace fails closed; all remain TEST/candidate. |

## 5. Acceptance and exclusions

Documentary disposition: F06/F07 defects acknowledged, reuse-first candidate, implementation and end-to-end compatibility HOLD. F08 distinction accepted at documentary level; no stage promotion. Existing competent component owners must demonstrate exact reference path, method and geometry authority, calibration/rights validity, review authenticity/subject binding, data custody and privacy, independent replay and scope-limited acceptance. No code change, tests, new claim UID, schema or route, live data, ledger commit, certification, field activity, deployment or valuation. Preserve prior S6, HERO, BMOMEGA, Living Web, GROS, CAP, RC15, ETERNITY, PRI and Source Lock restrictions. M04 remains HOLD until separately authorized; M05 and signed Canon unchanged.
