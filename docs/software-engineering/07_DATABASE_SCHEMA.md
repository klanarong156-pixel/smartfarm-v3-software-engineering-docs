# SmartFarm V3 — Database Schema Specification

**Revision:** DB-1.0  
**สถานะ:** Logical schema proposal; ไม่มี SmartFarm tables/migrations ใน checkout ปัจจุบัน.

## หลักการข้อมูล

ใช้ UTC สำหรับ server timestamps; เก็บ device timestamp และ ingest timestamp แยกกัน. เก็บ validity/freshness/source พร้อมค่าทุก measurement. เก็บ command request/ACK/event แบบ idempotent และตรวจ tenant/device scope ทุก query. ห้ามเก็บ password, private key, MQTT token หรือ credential ใน plaintext. Retention period และ export policy ต้องกำหนดก่อน deploy ตาม free-tier limits.

Database driver ปัจจุบันเป็น Drizzle ORM/MySQL (`drizzle/schema.ts`, `server/db.ts`) และมี `users` table สำหรับ OAuth เท่านั้น. Schema ต่อไปเป็นแบบ logical; ยังไม่มีการรัน migration.

## ตารางที่เสนอ

| Table | คีย์/ข้อมูลหลัก | ความสัมพันธ์/กติกา |
|---|---|---|
| `users` (existing) | `id`, `openId`, `email`, `role`, timestamps | ใช้ identity scaffold เดิม; ห้ามใช้ global `admin/user` อย่างเดียวตัดสิน device access. |
| `farms` | `farm_id`, `name`, `timezone_id`, `created_at` | Grouping logical; ไม่มีบัญชีการเงิน. |
| `devices` | `device_id`, `farm_id`, `display_name`, `firmware_version`, `interface_revision`, `capabilities_json`, `last_seen_at`, `created_at`, `updated_at` | `device_id` unique; ห้ามใส่ secret ใน JSON. `interface_revision` ต้องระบุ. |
| `device_memberships` | `user_id`, `device_id`, `role`, `granted_by`, `created_at`, `revoked_at` | Unique active membership; role `owner/operator/viewer`. |
| `device_state_latest` | `device_id`, `state_version`, `observed_at`, `ingested_at`, `time_state`, `mode`, `irrigation_state`, `fault_code`, `payload_json` | 1 current read-model/device; raw observation immutable in history/event where needed. |
| `telemetry_samples` | `sample_id`, `device_id`, `metric`, `value_decimal?`, `unit`, `valid`, `sampled_at`, `ingested_at`, `sequence_no?` | Index `(device_id, metric, sampled_at)`; invalid sample value null. ไม่สร้าง soil/flow metric หากไม่มี sensor. |
| `device_events` | `event_id`, `device_id`, `sequence_no?`, `event_type`, `severity`, `occurred_at?`, `ingested_at`, `source`, `correlation_id?`, `payload_json` | Unique `(device_id,event_id)`; insert idempotent. Audit sensitive actions separately. |
| `schedules` | `schedule_id`, `device_id`, `zone_id`, `enabled`, `local_time`, `timezone_id`, `duration_seconds`, `revision`, `updated_by`, `updated_at` | Validate overlap/range; no automatic action until device confirms valid time/config. |
| `commands` | `command_id`, `device_id`, `requested_by`, `idempotency_key`, `action`, `arguments_json`, `created_at`, `expires_at`, `delivery_state`, `result_code` | Unique `(device_id,idempotency_key)`; allow-listed action; no safety override. |
| `command_acks` | `ack_id`, `command_id`, `device_id`, `result`, `reason_code`, `ack_at`, `observed_state_json` | ACKs append-only; ACK is not physical confirmation. |
| `audit_log` | `audit_id`, `actor_user_id?`, `actor_device_id?`, `action`, `target_type`, `target_id`, `decision`, `request_id`, `created_at`, `details_redacted_json` | Append-only application audit; redact secrets/credentials. |

No finance, invoice, payment, accounting or billing tables.

## Data integrity and consistency

- Every entity uses explicit `device_id`/scope in query and foreign keys where supported.
- `telemetry_samples` dedupe by device sequence/message ID; events dedupe by `event_id`; commands by idempotency key.
- Store `sampled_at` separately from `ingested_at`; when device time invalid, preserve `uptime_ms` and nullable UTC timestamp.
- Latest-state projection can be rebuilt from accepted device observations/events. UI sees `STALE` based on configured threshold, not silent `OFF`.
- Deleting a user revokes membership; it must not erase safety/event evidence or device ownership without an approved transfer workflow.

## Retention, cost and migrations

Retention is `TBD` until provider quota, export/backup, and owner requirement are approved. When free quota is near limit, alert and apply documented archival/deletion policy; never silently drop safety events. No paid storage/DB plan may be enabled without approval. Migrations must be versioned, reversible where practical, tested against an isolated database, and must not run against shared production data as part of tests.

## Current implementation gap

`drizzle/schema.ts` and `drizzle/0000_initial_users.sql` define auth user data only. `drizzle/migrations/` has no SmartFarm migration. No device/telemetry/event/command/schedule persistence is implemented. This specification does not create or apply schema changes.
