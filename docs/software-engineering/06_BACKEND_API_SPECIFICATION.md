# SmartFarm V3 — Backend/API Specification

**Revision:** API-1.0  
**สถานะ:** Proposed contract; current server ยังไม่มี SmartFarm endpoints.

## หลักการ

Backend เป็น control-plane/read-model สำหรับผู้ใช้และอุปกรณ์. ไม่ควบคุม GPIO โดยตรงและไม่เป็นเงื่อนไขจำเป็นของ local operation หรือ hardware emergency stop. ทุก endpoint ตรวจ identity, device membership, role, payload และ idempotency. API ห้ามแสดงคำสั่งว่า physical state เปลี่ยนจนได้รับ fresh device state/feedback.

Base path: `/api/v1`. JSON UTF-8; response มี `requestId`, `serverTimeUtc`, `data` หรือ `error`. ใช้ RFC3339 UTC, pagination แบบ cursor และ bounded payloads.

## Endpoints ที่เสนอ

| Method/Path | สิทธิ์ | หน้าที่ |
|---|---|---|
| `GET /healthz` | public, minimal | Readiness ที่ไม่เปิดเผย config/secret; ตอบ 2xx เมื่อ API process พร้อมเท่านั้น. |
| `GET /devices` | authenticated member | รายการอุปกรณ์ใน scope ผู้ใช้ พร้อม last-seen/freshness. |
| `GET /devices/{deviceId}` | device viewer+ | Metadata และ capability ที่อนุมัติ. |
| `GET /devices/{deviceId}/state` | device viewer+ | Last observed state, command demand แยกจาก feedback, timestamp, freshness, time state, faults. |
| `GET /devices/{deviceId}/telemetry?from&to&cursor` | device viewer+ | Historical samples, validity, unit, source และ cursor. |
| `GET /devices/{deviceId}/events?since&cursor` | device viewer+ | Event/fault history; event IDs unique, order by device time and ingest time. |
| `GET /devices/{deviceId}/schedules` | operator+ | อ่าน schedule ที่ validate แล้ว. |
| `PUT /devices/{deviceId}/schedules/{scheduleId}` | operator+, re-auth as configured | สร้าง/แก้ schedule version; ไม่ทำให้ execute จน device time/config/safety gate ผ่าน. |
| `POST /devices/{deviceId}/commands` | operator+ | สร้าง command request; ต้องมี `Idempotency-Key`, action, bounded arguments, expiresAt และ reason/context. |
| `GET /devices/{deviceId}/commands/{commandId}` | member | อ่าน delivery/ACK/observed lifecycle. |
| `GET /me` | authenticated | Current human identity/roles; ปัจจุบัน scaffold มี tRPC `auth.me`, ไม่ใช่ API contract ข้างต้น. |

ไม่มี endpoint `reset-estop`, `force-output`, `set-safety-input`, `set-commissioned` หรือ raw GPIO. Remote stop เป็น software request เท่านั้น.

## Command lifecycle

`QUEUED → SENT → RECEIVED → ACCEPTED/REJECTED → OBSERVED/EXPIRED/TIMED_OUT`. สถานะ `ACCEPTED` หมายถึง firmware รับคำขอผ่าน validation; ไม่ยืนยัน output/load. Backend ผูก MQTT `commandId`, API idempotency key, request user และ response event. Duplicate key คืนผลเดิม ไม่สร้างคำสั่งซ้ำ. เมื่อ ACK ไม่มาให้ timeout พร้อม state `UNKNOWN/STALE`, ห้าม assume stop/success.

Command allow-list จาก `05_MQTT_TOPIC_SPECIFICATION.md`: `set_mode`, `start_zone`, `stop_irrigation`, `set_light`, `request_state`. การเริ่ม irrigation ปฏิเสธเมื่อเวลาหรือ safety state ไม่ valid. Emergency stop ไม่ผ่าน backend.

## Error contract

Error codes แบบคงที่: `UNAUTHENTICATED`, `FORBIDDEN`, `NOT_FOUND`, `VALIDATION_FAILED`, `DEVICE_OFFLINE`, `STATE_STALE`, `TIME_INVALID`, `SAFETY_NOT_READY`, `IDEMPOTENCY_CONFLICT`, `RATE_LIMITED`, `DEPENDENCY_UNAVAILABLE`, `COMMAND_EXPIRED`. ไม่คืน raw stack traces, DB errors, secrets หรือ credentials.

`DEVICE_OFFLINE` ไม่ทำให้ API ส่ง command ไปค้างเป็น stale queue. เมื่อ device reconnect ให้ส่งเฉพาะ command ที่ยังไม่หมดอายุและได้รับอนุมัติ policy; baseline ใช้ fail closed และ expire pending commands.

## Authorization

Device-scoped RBAC: `owner` จัดการ membership/config; `operator` ส่ง commands/schedules ที่ allow-list; `viewer` อ่านเท่านั้น. Device/service identity แยกจาก human roles. Access check ต้องบังคับที่ API layer ทุกครั้ง ไม่เชื่อค่า role ที่ browser ส่งมา. Role assignment/audit ต้องบันทึก actor, target, time และ decision.

## Current implementation gap

`server/routers.ts` ปัจจุบันมี `system`, `auth.me` และ `auth.logout`; ยังไม่มี route ตาม specification. การมี Express/tRPC scaffold หรือ OAuth ไม่ได้หมายความว่า SmartFarm API พร้อมใช้งาน.
