# SmartFarm V3 — MQTT Topic Specification

**Revision:** MQTT-1.0  
**สถานะ:** Proposed contract; broker/credentials/ACL ยังไม่ provisioned. MQTT เป็น optional transport เท่านั้น.

## Topic namespace และ policy

Root: `smartfarm/v3/{deviceId}`. `deviceId` เป็น lowercase ASCII ID ที่ provision โดย owner และต้อง map กับ identity ที่ backend อนุมัติ. ห้าม wildcard สำหรับ client ปกติ.

| Topic | Direction | QoS | Retain | Use |
|---|---|---:|---:|---|
| `.../telemetry` | Device → broker | 1 | No | DHT/measurements และ observed interface states พร้อม validity/freshness. |
| `.../state` | Device → broker | 1 | Yes, last-known only | Snapshot ของ device mode, time state, observed demands/feedback, fault และ timestamp. Consumer ต้องตรวจ age. |
| `.../event` | Device → broker | 1 | No | Event/fault/reboot/state transition; deduplicate ด้วย `eventId`. |
| `.../availability` | Device → broker | 1 | Yes | Online/offline marker แบบ last-known; ไม่ใช่ proof ของ hardware state. |
| `.../command/request` | Authorized backend → device | 1 | **No** | Request ที่มี command ID, expiry และ device target. Device ต้องตรวจ retained property. |
| `.../command/ack` | Device → backend | 1 | No | Accepted/rejected/result; correlated ด้วย command ID. |

ไม่มี topic สำหรับ E-stop reset, safety bypass หรือ raw GPIO write. Configuration update ผ่าน command topic ไม่อนุญาตใน baseline นี้.

## Payload envelope

JSON UTF-8, bounded size และ schema-versioned:

```json
{
  "schemaVersion": 1,
  "deviceId": "device-id",
  "messageId": "unique-id",
  "type": "state|telemetry|event|command|ack",
  "occurredAtUtc": "RFC3339-or-null",
  "uptimeMs": 12345,
  "payload": {}
}
```

UTC field เป็น null หาก device time ไม่ valid. Telemetry แต่ละค่าใช้ `{value, unit, valid, sampledAtUtc, ageMs}`; invalid ต้อง `value:null`. Safety input ใช้ `UNKNOWN/ASSERTED/CLEAR/INVALID/STALE` ตาม interface contract. Secrets ห้ามอยู่ใน payload.

Command payload มี `commandId`, `issuedAtUtc`, `expiresAtUtc`, `requestedBy`, `action`, `arguments`. Commands ที่มี expiry แต่ device time ไม่ valid ต้อง reject. Broker message รับได้ไม่เท่ากับ execute.

## Allowed command actions

Baseline allow-list: `set_mode`, `start_zone`, `stop_irrigation`, `set_light`, `request_state`. `start_zone` รับเฉพาะ configured zone และ bounded duration. `stop_irrigation` เป็น software request ไม่ใช่ Emergency Stop. ไม่มี `reset_estop`, `clear_safety`, `force_output`, arbitrary GPIO หรือ safety-flag command. Local device safety manager เป็น final decision point.

## ACK/result lifecycle

`command/ack` ระบุ `commandId`, `result` (`RECEIVED`, `ACCEPTED`, `REJECTED`, `COMPLETED`, `TIMEOUT`), `reasonCode`, `observedState`, `deviceTimeState`, `eventId?`. `ACCEPTED` ไม่ใช่ผลกายภาพ. Dashboard ต้องรอ fresh observed state/feedback และแสดง timeout/unknown หากไม่มี telemetry. ACK ซ้ำต้องเป็น idempotent.

## Delivery, replay และ authorization

- Commands QoS 1 แต่ retain ต้องปิดทั้งฝั่ง publisher/ACL และ reject ที่ client เมื่อ packet retain flag เป็นจริง.
- ใช้ TLS server validation, per-device credentials/identity, least-privilege ACL และ command ID dedup store แบบ bounded.
- Expired, duplicate, wrong-device, malformed, oversize, unknown action หรือ unauthorized command ต้อง reject โดยไม่เปลี่ยน output.
- Reconnect ส่ง fresh snapshot; ห้าม replay queue ของ actuator commands.
- Broker outage ไม่หยุด local control. ไม่มี MQTT/Cloud path สำหรับ emergency stop.
- Current PubSubClient callback ไม่เปิดเผย retained flag ใน callback ปกติ; ห้ามเปิด command subscription จน adapter ผ่านการทดสอบ retained rejection.

## Retention และ versioning

เฉพาะ `state` และ `availability` เป็น retained last-known data; ทุก consumer ต้องแสดง age และ mark stale เมื่อหมด freshness window. `telemetry`, `event`, `command`, `ack` ห้าม retain. Retention/freshness intervals ต้องตกลงก่อน production; ไม่กำหนดค่าอายุเป็นข้อเท็จจริงในฉบับนี้. Breaking schema change เพิ่ม major version/topic root ใหม่.

## Current implementation status

Firmware ตั้งค่า TLS client แต่ไม่มี `mqtt.connect()`, publish หรือ subscribe. ไม่มี EMQX endpoint, credentials, ACL, command parser หรือ broker tests. Specification นี้ยังไม่ใช่การเปิดใช้ remote control.
