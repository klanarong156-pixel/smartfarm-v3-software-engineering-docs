# SmartFarm V3 — Software Requirements

**Revision:** SE-1.0  
**สถานะ:** Baseline for owner review; ไม่มีข้อกำหนดใดอนุมัติ Hardware Interface แทนผู้รับผิดชอบด้าน hardware ได้  
**Priority:** MUST = release gate; SHOULD = เป้าหมายก่อน production; FUTURE = ไม่อยู่ใน release แรก.

## ขอบเขต

Manus/ทีมพัฒนารับผิดชอบ Software Engineering เท่านั้น: firmware, local software control, MQTT contract, backend/API, database, dashboard, authentication/authorization, event/notification software, test/simulation, repository/CI และ deployment configuration ภายใต้บริการฟรี. ไม่รับผิดชอบการออกแบบวงจร, การคำนวณสาย/ratings, การเลือก breaker/contactor/overload, electrical drawing หรือการติดตั้ง.

ระบบบัญชี, billing, payment และ finance ไม่อยู่ในขอบเขต.

## Functional requirements

| ID | Priority | Requirement | Acceptance evidence |
|---|---|---|---|
| REQ-IO-001 | MUST | คง K1=Pump demand, K2=Zone 1, K3=Zone 2, K4=Pavilion Light. DHT11=air temperature/RH. Pump feedback, overload feedback และ E-stop status เป็น input roles. | Static mapping checks และ interface contract ระบุ signal role ตรงกันทุก component. |
| REQ-IO-002 | MUST | ห้ามสมมติ pin, polarity, voltage, isolation, normally-open/closed หรือสถานะ safety input จน Interface Specification และ hardware-side acceptance ได้รับการยืนยัน. | Missing/unknown input ทำให้ start inhibit; config ไม่สามารถเปลี่ยน UNKNOWN ให้ VERIFIED โดยไม่มี evidence. |
| REQ-SAFE-001 | MUST | Hardware E-stop ต้องเป็นอิสระจาก software. Software E-stop/stop command ไม่ใช่ safety circuit และไม่ใช่หลักฐานว่ากำลังถูกตัด. | Architecture review แสดง emergency path ไม่ผ่าน cloud; software tests ไม่อ้าง physical interruption. |
| REQ-SAFE-002 | MUST | Safety input unknown, stale, invalid หรือ contradictory ต้อง inhibit AUTO และการเริ่ม irrigation. ไม่มีการอ้าง dry-run protection หากไม่มี flow/pressure/current sensor ที่ยืนยันแล้ว. | Fault-injection tests; UI/API แสดง unknown;ไม่มี dry-run status ที่ไม่มี sensor. |
| REQ-CTRL-001 | MUST | AUTO และ MANUAL ใช้ Safety Manager/state machine เดียวกัน; pump ต้องมี zone ที่อนุญาต และเปิดได้ครั้งละหนึ่ง zone. | Unit/property tests พิสูจน์ invariants สำหรับทุก command path. |
| REQ-CTRL-002 | MUST | ไม่มี valid และ fresh device time ให้ inhibit AUTO. Freshness threshold, timezone และ schedule policy ต้องเป็น configuration ที่ review แล้ว. | Cold boot/offline/stale-clock tests ปฏิเสธ AUTO; policy ที่ยังไม่กำหนดคง AUTO disabled. |
| REQ-CTRL-003 | MUST | Reboot/watchdog/reset ต้องเริ่มด้วย output demand OFF และห้าม auto-restart pump หรือ replay irrigation command/schedule. | Simulated reset ในทุก state; ไม่มี ON restore/replay. |
| REQ-CTRL-004 | MUST | Local control ใช้งานได้โดยไม่พึ่ง Internet, MQTT หรือ Cloud; network loss ห้ามทำให้ local stop path สูญหาย. | Isolated LAN/AP test; disconnect WAN/broker แล้ว local command/stop ยังทำงาน. |
| REQ-CTRL-005 | MUST | Zone 3/4 รองรับในอนาคตผ่าน logical extension; ไม่เปลี่ยนหน้าที่ K1–K4. | Architecture/contract test ตรวจ relay IDs คงที่; feature ไม่เปิดก่อน interface review. |
| REQ-DATA-001 | MUST | ทุก status มี observed timestamp, freshness และ source; แสดง UNKNOWN/STALE แยกจาก OFF/healthy. | UI/API contract test ยืนยัน unknown ไม่ถูกแปลงเป็น false/off/zero. |
| REQ-COMM-001 | MUST | MQTT optional; device local control ไม่หยุดเมื่อ broker หาย. Command ต้อง validate identity/schema/expiry/dedup/retained flag ก่อนเข้าคิว. | Broker simulation ครอบคลุม invalid, expired, duplicate, retained และ reconnect. |
| REQ-COMM-002 | MUST | ไม่มี MQTT/Cloud command สำหรับ hardware E-stop reset; ACK แยก accepted/rejected/applied/observed. | Contract tests ปฏิเสธคำสั่ง reset และ state ไม่เปลี่ยนจาก ACK อย่างเดียว. |
| REQ-API-001 | MUST | API แยกการอ่านสถานะกับ command request; server ทำ authorization ทุก request และส่ง command ID/ผล ACK กลับ. | API tests ครอบคลุม role, device scope, idempotency และ denied-by-default. |
| REQ-SEC-001 | MUST | Browser ไม่เก็บ MQTT/device secrets; human identity แยกจาก device identity; least privilege และ credential rotation มี flow. | Security review และ secret-scan; ไม่มี secret ใน bundle/log/repository. |
| REQ-LOG-001 | SHOULD | เก็บ event ที่เกิดซ้ำได้อย่าง idempotent พร้อม source, sequence/time, severity และ correlation ID. | Duplicate ingest ไม่สร้าง event ซ้ำ; UI แสดง source/เวลา. |
| REQ-TEST-001 | MUST | Software state machine, time, transport และ APIs ทดสอบด้วย fake clock/I/O/broker; ห้ามนับ simulation เป็น hardware test. | CI รายงานแยก unit, integration, simulation และ hardware test. |
| REQ-COST-001 | MUST | ค่าเป้าหมาย 0 บาท; ห้ามเปิด service/plan ที่มีค่าใช้จ่ายโดยไม่มี approval. | Cost register ระบุ free tier, quota, retention และ behavior เมื่อ quota เต็มก่อน deploy. |
| REQ-SCOPE-001 | MUST | ไม่มีบัญชี/การเงิน/billing/payment feature. | Schema/API/UI review ไม่มี finance tables/routes/screens. |

## Non-functional requirements

- UI ภาษาไทยเป็นหลัก, ใช้ได้บนมือถือ, keyboard accessible และแสดง freshness/state ชัดเจน.
- Commands มี idempotency key, deadline และ deterministic result; retry ต้องไม่สร้างการสั่งซ้ำ.
- Event/API schema ต้อง version ได้และ reject unknown critical fields.
- Local control ต้องไม่รอ network request ไป cloud ก่อนให้ผู้ใช้หยุด local operation.
- Test data และ simulation ต้องระบุชัดว่าเป็น simulated; production UI ห้ามนำมาแสดงเป็น telemetry จริง.
- Logs ต้องไม่บันทึก password, token, private key หรือ full sensitive payload.

## Release gates

1. Hardware Interface มี revision/ผู้ยืนยัน semantics และ acceptance evidence; safety inputs ที่ยังไม่ยืนยันคง inhibit.
2. Firmware requirements ผ่าน deterministic simulation และ code review; no auto-restart property ผ่าน.
3. MQTT/API/security contracts ผ่าน integration tests ใน isolated environment.
4. Dashboard ใช้ test API/fixture ที่ระบุ simulated และแสดง unknown/stale โดยไม่ตีความว่า OFF.
5. ค่าใช้จ่าย/บริการฟรี/ข้อจำกัด backup-retention ได้รับการทบทวน; deployment ทำได้หลังอนุมัติแยกต่างหาก.
