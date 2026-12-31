# SmartFarm V3 — Software Architecture Specification

**Revision:** SE-1.0  
**สถานะ:** Target architecture for review; implementation ยังไม่เริ่ม  
**ขอบเขต:** Software Engineering และ logical interfaces เท่านั้น.

## สถาปัตยกรรมปัจจุบัน

Repository มี React 19/Vite client, Express/tRPC server, OAuth/session scaffold, Drizzle/MySQL `users` schema และ ESP8266 firmware prototype. Dashboard เป็น disconnected/view-only. ไม่มี SmartFarm device endpoints, telemetry pipeline, command service, schedule service หรือ event database. ไม่มี broker connection ใน firmware. มี Dockerfile และ scripts สำหรับ build แต่ยังไม่มี SmartFarm deployment configuration ที่อนุมัติ.

## Target architecture

1. **ESP8266 Firmware:** ควบคุม GPIO ตาม mapping คงที่; ตรวจ input contract; เป็นจุดตัดสินใจสุดท้ายของ software interlocks. ทุก local/remote request เข้าผ่าน Safety Manager เดียวกัน.
2. **Local interface:** UI/API บนอุปกรณ์หรือเครือข่ายสวนที่ทำงานได้โดยไม่มี Internet. การเริ่ม/หยุดผ่าน local network ต้องไม่พึ่ง MQTT/Backend. AP provisioning/authentication policy เป็น decision gate.
3. **MQTT broker:** transport เสริมสำหรับ telemetry, event และ command ระหว่าง device กับ backend. Broker/Internet ห้ามเป็นเงื่อนไขของ hardware E-stop หรือ local stop.
4. **Backend/API:** จัดการ human identity, device membership, read models, schedule/config requests, command lifecycle และ audit log. Backend ห้ามเขียน GPIO หรือยืนยันการทำงานจากการส่งคำสั่งเพียงอย่างเดียว.
5. **Database:** เก็บ device metadata, membership, observed telemetry/state, command/ACK, events และ schedules. ไม่เก็บรหัสผ่าน device แบบ plaintext และไม่มีบัญชี/การเงิน.
6. **Dashboard V3:** อ่าน backend read model, freshness และ command status; แสดง unknown/stale แยกจาก healthy. UI ไม่เข้าถึง broker credentials.

## Data/control boundaries

- Device output demand, device feedback และ actual load state เป็นคนละข้อมูล. Backend/UI ต้องเก็บ observed time และ source ของ state.
- Software E-stop เป็น request/indication ได้เท่านั้น. Emergency interruption ต้องไม่ขึ้นกับ MCU, Wi-Fi, MQTT, Cloud หรือ Dashboard.
- Hardware safety inputs ถือเป็น `UNKNOWN/UNVERIFIED` จน Hardware Interface มี acceptance evidence. Unknown ต้องไม่อนุญาต AUTO/irrigation.
- Local MANUAL, AUTO และ remote request ใช้ state machine/interlocks ชุดเดียวกัน. Internet loss ทำให้ remote status stale แต่ไม่ปิด local control.
- Reboot เริ่ม outputs OFF; ต้องมีการกระทำเริ่มใหม่อย่างชัดเจนหลัง state/safety/time checks.

## Logical interfaces

ใช้ `03_INTERFACE_SPECIFICATION.md` เป็น contract ของ signal roles, states และ validation gates. เอกสารนั้นไม่กำหนดวงจร, แรงดัน, current, isolation design, protection หรือวิธีเดินสาย. Fixed mapping K1–K4 ห้ามเปลี่ยน.

## Availability, trust และ failure behavior

- เมื่อ MQTT/Backend ขาด: หยุดส่ง remote command, แสดงข้อมูล stale, คง local control ที่อนุญาต, ห้าม replay คำสั่งเก่า.
- เมื่อ device time ไม่ valid/fresh: inhibit AUTO และปฏิเสธคำสั่งที่พึ่ง deadline.
- เมื่อ safety interface unknown, contradictory หรือ stale: inhibit start; ขจัด software output demand ตาม state policy; บันทึก fault.
- เมื่อ API/DB unavailable: UI ระบุ disconnected; local device ไม่รอ cloud เพื่อทำงานที่ได้รับอนุญาต.

## การขยาย Zone 3/4

Zone 3/4 เป็น future scope. ใช้ logical `zoneId` และ capability registry แยกจาก K1–K4. การเพิ่ม I/O ในอนาคตต้องมี interface revision, mapping review และ test plan แยกต่างหาก; ห้ามใช้ K1–K4 ซ้ำหรือเปลี่ยนหน้าที่.

## Cost and deployment boundary

เป้าหมายค่าใช้จ่าย 0 บาท. ไม่เลือก/เปิดบริการเสียเงินโดยไม่มีการอนุมัติ. ก่อน deploy ต้องระบุ free-tier limits, data retention, sleep/availability behavior, export/backup และผลเมื่อ quota หมด. Preview/local build ไม่ใช่ production. ห้าม deploy หรือเปิด public access ในงานนี้.

## UX design ที่ยังคงใช้

คงแนว “แผงสวน”: ภาษาไทย, mobile-first, สถานะชัด, warning เด่น, ไม่ใช้ sample values ที่ดูเป็นข้อมูลจริง, ไม่มี optimistic relay status และไม่ทำ animation ที่สื่อ state เปลี่ยนเอง. Theme เดิมใน `architecture.md` ยังคงใช้ได้เมื่อพัฒนา Dashboard.

## เอกสารประกอบ

- Requirements: `02_SOFTWARE_REQUIREMENTS.md`
- Logical I/O contract: `03_INTERFACE_SPECIFICATION.md`
- Firmware: `04_FIRMWARE_FUNCTIONAL_SPECIFICATION.md`
- MQTT/API/DB: `05_MQTT_TOPIC_SPECIFICATION.md`, `06_BACKEND_API_SPECIFICATION.md`, `07_DATABASE_SCHEMA.md`
- Dashboard/security/test/roadmap: `08_DASHBOARD_FUNCTIONAL_SPECIFICATION.md`, `09_SECURITY_SPECIFICATION.md`, `10_SOFTWARE_TEST_PLAN.md`, `11_IMPLEMENTATION_ROADMAP.md`
