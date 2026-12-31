# SmartFarm V3 — Firmware Functional Specification

**Revision:** FW-1.0  
**สถานะ:** Target behavior; current prototype ยังไม่ผ่าน product acceptance.  
**Interface contract:** `03_INTERFACE_SPECIFICATION.md`.

## Module boundaries

Firmware แบ่งเป็น Boot/Configuration, I/O adapter, Safety Manager, Irrigation state machine, AUTO scheduler, MANUAL/local command handler, Time Manager, DHT manager, MQTT adapter, event logger และ health/recovery module. Hardware-specific semantics ต้องอยู่ใน I/O adapter ที่ผ่าน interface review. MQTT callback ห้ามเขียน GPIO.

## Fixed I/O assignments

K1 pump demand, K2 Zone 1, K3 Zone 2, K4 Pavilion Light. DHT11 air temperature/RH. Pump feedback, overload feedback และ E-stop status เป็น inputs. Source pin references ณ วันที่ audit อยู่ใน `03_INTERFACE_SPECIFICATION.md`; pins/polarity ยังไม่ถือว่าได้รับอนุมัติจาก hardware.

## Boot and recovery

1. เริ่ม outputs เป็น OFF demand ก่อนอ่าน config/เชื่อม network; ห้าม restore output state จาก storage.
2. เริ่ม MANUAL หรือ `DISABLED` state; ห้ามเริ่ม irrigation จาก schedule/คำสั่งค้าง.
3. ตรวจ config version/range/integrity. Missing/corrupt config ต้อง fail closed.
4. Safety input ที่ไม่ยืนยันเป็น UNKNOWN. ไม่ยอมรับ software config flag เป็นหลักฐาน hardware.
5. Watchdog/reset ทำให้ outputs OFF และ log reset reason เมื่อทำได้. หลัง reboot ต้องมี deliberate start request ใหม่.

## Irrigation state machine

Target states: `IDLE`, `VALIDATING`, `ZONE_SETTLING`, `PUMP_STARTING`, `RUNNING`, `STOPPING`, `COOLDOWN`, `FAULT_LATCHED`. ทุก state transition ใช้ monotonic timer สำหรับ elapsed intervals.

Start sequence: validate mode/time/config/freshness/safety inputs; ตรวจ zone ID และ duration; เปิดเฉพาะ zone ที่เลือก; รอ settle interval ที่อนุมัติ; re-check safety; สั่ง K1; รอ pump feedback ตาม timeout ที่ approved; run bounded duration; ปิด K1; รอ feedback stop; cooldown; ปิด zone; log outcome. Exact timings ต้องเป็น config/versioned requirement และห้ามถือค่าปัจจุบันเป็น hardware validated.

Invariants:

- `K2 && K3` ห้ามเป็นจริงพร้อมกัน.
- `K1` irrigation demand อนุญาตได้เฉพาะเมื่อ state เป็น `RUNNING`/validated start transition และมี zone เดียวที่เลือก.
- Unknown/stale safety input, pump feedback ก่อน start, invalid time สำหรับ AUTO, invalid config หรือ latched fault ต้อง reject start.
- Stop request ถอน irrigation demand ผ่าน state machine; hardware E-stop ไม่รอ state machine.
- ห้าม auto-reset fault หรือ auto-restart pump หลัง reboot/reconnect.

## AUTO/MANUAL และเวลา

MANUAL เป็น local request ผ่าน authenticated local interface; AUTO รับ schedule ที่ผ่าน validation. ทั้งสอง mode ผ่าน Safety Manager เดียวกัน. AUTO ต้อง `TIME_VALID` และ fresh; freshness limit, timezone/DST, schedule overlap และ time-source policy ยังต้องอนุมัติ. เมื่อ cold boot/offline/clock rollback/stale time ให้ inhibit AUTO. No schedule replay after reboot. MANUAL/local safe stop ไม่ต้องใช้ Internet หรือ trusted UTC.

## Local AP/control

AP หรือ local network เป็นเพียง transport; ต้องมี local command handler, authentication, CSRF/origin policy ตาม client type, rate limits และ device-side authorization. การเปิด AP อย่างเดียวไม่ใช่ control. AP provisioning ต้องไม่ใช้ open/default password. Local UI/API ต้องทำงานเมื่อ WAN และ broker ขาด. หากยังไม่มี local control implementation ให้ feature ถือ BLOCKED; ห้ามเปิด relay outputs.

## DHT และ feedback

DHT11 sample แสดง air temperature/RH พร้อม timestamp, validity และ freshness. Invalid read ไม่แทนด้วยค่าศูนย์หรือค่าก่อนหน้าเป็น current. Pump feedback ใช้เฉพาะสถานะ interface ที่ยืนยันแล้ว; ไม่ใช่ flow, pressure, current หรือ dry-run evidence. ไม่มี dry-run protection claim จนมี sensor/interface ที่รองรับและผ่าน tests.

## Events/configuration

Structured event fields: `eventId`, `deviceId`, `type`, `severity`, `occurredAtUtc?`, `uptimeMs`, `state`, `source`, `correlationId?`, `schemaVersion`. เวลา UTC ที่ไม่มี valid timeให้เป็น null และใช้ uptime สำหรับ local ordering. Log ไม่ใส่ secret. Configuration update ต้อง schema-validate, bounded size และ atomic commit; safety/commissioning config ห้ามแก้จาก browser/MQTT โดยไม่มี approved local process.

## MQTT boundary

MQTT transport optional. Device reconnect ไม่ส่ง/เล่นซ้ำ command เก่า. คำสั่งถูก parse/validate, ตรวจ retained flag, identity, expiry, duplicate และ local safety ก่อน state machine. ถ้า client API ตรวจ retained flag ไม่ได้ ให้ actuator subscription ปิดอยู่. MQTT failure ไม่เปลี่ยนความสามารถ local stop.

## Current source status

Current source มีบาง state transitions และ timeout แต่ไม่มี AUTO scheduler, local command handler, fault reset workflow, real safety inputs, MQTT connect/publish/subscribe, persistent event log หรือ stale DHT behavior. `requestIrrigation()` ไม่ถูกเรียกจาก user-facing control path. รายละเอียด Audit อยู่ใน `00_AUDIT_REPORT.md`.
