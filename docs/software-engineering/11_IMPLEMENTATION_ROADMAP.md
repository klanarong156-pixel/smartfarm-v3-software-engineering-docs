# SmartFarm V3 — Implementation Roadmap

**Revision:** ROADMAP-1.0  
**สถานะ:** แผนเสนอ; implementation source ยังไม่เริ่มในงานนี้. งานทุกระยะต้องคง no commit/push/merge/deploy จนได้รับอนุมัติ.

## ลำดับงานและ gates

| Phase | งานหลัก | สถานะเริ่มต้น | Exit criteria |
|---|---|---|---|
| 0 — Audit/baseline | Source/architecture audit, scope reset, requirements/specifications | **PARTIAL PASS / docs baseline prepared** | Owner review เอกสาร; traceability ระหว่าง requirements/contracts. |
| 1 — Interface contract | ยืนยัน logical input/output roles, states, pin/transport mapping และ test evidence จาก hardware provider | **BLOCKED — WAITING FOR OWNER/interface evidence** | Interface revision approved; unknown safety inputs ยังคง inhibit. ไม่ทำ electrical design ใน software scope. |
| 2 — Firmware testable core | แยก I/O adapter/state machine/time/config/logging; fake clock/I/O tests; fail-closed behavior | **NOT STARTED** | Unit/property tests ผ่าน; no auto-restart; source review; no hardware activation. |
| 3 — Local control | Local AP/LAN auth, local command API/UI, offline behavior, shared safety manager | **BLOCKED by local-access decisions and interface gate** | Isolated LAN test ยืนยัน Internet-independent operation; UI/API access control ผ่าน. |
| 4 — MQTT transport | เลือก client adapter ที่ตรวจ retained flag ได้; implement topic/payload/ACK/TLS/ACL/dedup | **BLOCKED — current source does not connect** | Isolated broker tests pass; broker loss/reconnect safe; production broker ยังไม่จำเป็น. |
| 5 — Backend/API/Database | Device auth, memberships/RBAC, read models, commands/ACK, events/schedules, migrations | **NOT STARTED** | Contract, isolated DB tests, authorization/idempotency pass. No production/shared DB writes. |
| 6 — Dashboard integration | API read model, telemetry freshness, command lifecycle, unknown/stale/error UX, tests | **PARTIAL — static view-only prototype** | Desktop/mobile/accessibility/regression tests; no optimistic state; controls gated by authorization. |
| 7 — Security and resilience | Threat review, secret provisioning/rotation, rate limits, replay/fault injection, backup/retention | **BLOCKED pending design/implementation** | Security test matrix pass; secrets absent from repo/browser/log; recovery documented. |
| 8 — Free-tier deployment config | Compare zero-cost options, quotas/sleep/backup/region/data limits; configure only selected approved target | **BLOCKED — no provider/cost decision** | Written cost approval confirming $0 target and quota-exhaustion behavior; no paid service. |
| 9 — Release readiness | End-to-end software acceptance, approvals, change review, deployment authorization | **NOT AUTHORIZED** | Owner approval per release; all MUST requirements pass; separate hardware/field acceptance remains with responsible party. |

## Dependency order

`Requirements → Interface Specification approval → firmware testable core → local control → MQTT/backend integration → Dashboard integration → security/resilience → cost-approved deployment → release approval`.

Backend/dashboard mock development can proceed independently of hardware only if every device value stays simulated/unknown and no real command transport is enabled. Production control cannot proceed until interface and safety requirements are resolved.

## Zero-cost service policy

Use repository tools and self-hosted/local simulation where possible. Any hosted DB, broker, email/push, domain, object storage, monitoring, CI minutes or deployment provider must be recorded with pricing/limits and disabled if it could incur charges. Free tier is not assumed to be permanent or adequate. No paid service additions without explicit owner approval. Do not design accounting or billing features.

## Change control

Each phase produces versioned specs/tests and change record. Keep fixed relay map. Additive Zone 3/4 support requires a new logical interface revision but does not alter K1–K4. Never enable commissioning based solely on a software flag. Commit/push/merge/deploy only after explicit authorization; do not treat this roadmap as permission to operate equipment.
