# SmartFarm V3 — Dashboard Functional Specification

**Revision:** DASH-1.0  
**สถานะปัจจุบัน:** View-only prototype; device/backend integration ยังไม่มี.

## เป้าหมายหน้าจอ

Dashboard V3 ภาษาไทยสำหรับ desktop/mobile แสดงสถานะจริงที่ได้รับจาก API/device. การแสดง `UNKNOWN`, `STALE`, `DISCONNECTED`, `PENDING`, `ACKNOWLEDGED`, `REJECTED` และ `TIMEOUT` ต้องแยกจาก `OFF`, `HEALTHY` หรือ `STOPPED`. ค่าไม่มีข้อมูลให้แสดงเป็น “ไม่ทราบ/ยังไม่มีข้อมูลยืนยัน”, ไม่ใช่ 0 หรือค่าตัวอย่าง.

## Views และข้อมูล

- **ภาพรวม:** connection, freshness, device mode/time, pump demand/feedback, Zone 1/2, pavilion light, DHT11 air temperature/humidity, safety-input status และ fault.
- **ตารางรดน้ำ:** schedule version, timezone, next run, device time validity และ reason ที่ AUTO ถูก inhibit.
- **เหตุการณ์:** append-only events, severity, source, device time/ingest time, correlation/command ID และ filter/pagination.
- **Device detail:** firmware/interface revision, last-seen, capabilities และ integration health. ไม่แสดง secrets.

Dashboard ต้องไม่แสดง soil moisture, water flow, pressure หรือ dry-run state หากไม่มี sensor ที่ติดตั้งและยืนยัน.

## Controls

ระยะแรกทุก actuator controls disabled. เมื่อ implementation ผ่าน security/safety gates จึงเปิดเฉพาะ actions ที่ API อนุญาต. ก่อนส่งคำสั่งแสดง target, zone/duration หรือ action, expiry และ confirmation ตาม risk policy. หลังส่ง แสดง command ID และ pending state; ห้ามเปลี่ยน equipment card เป็น ON จาก click หรือ API acceptance. ต้องรอ fresh observed telemetry/feedback.

ปุ่ม software stop เป็นคำขอหยุดผ่าน control path ไม่ใช่ Emergency Stop. UI ต้องระบุอย่างเด่นชัดว่า hardware E-stop ใช้งานนอก Dashboard และ Cloud/MQTT ไม่ใช่ทางหยุดฉุกเฉิน.

## Freshness and safety presentation

แต่ละ data group แสดง `observedAt`, age และ source. Stale threshold มาจาก contract/config ที่ review แล้ว. Safety input missing/stale/invalid แสดง UNKNOWN/UNVERIFIED และ inhibit control. Safety banner ห้ามแสดง “ปลอดภัย/พร้อมใช้งาน” จากการไม่มี alarm. Pump feedback ไม่ถูกเรียกว่า water flow.

## Responsive/accessibility

คง mobile-first single-column layout สำหรับจอแคบ, controls ไม่อาศัย hover, semantic headings/landmarks, accessible labels, visible focus, keyboard navigation และสีไม่เป็นสัญญาณสถานะเพียงอย่างเดียว. Thai labels ต้องบอกสถานะและ action. Respect `prefers-reduced-motion`.

## Empty/error states

- ไม่มี device: ระบุว่าไม่เชื่อมต่อและไม่สร้าง sample data.
- API offline: ใช้ cached data ได้เฉพาะเมื่อประทับเวลาชัดว่า stale; ไม่เปิด control จาก cache.
- MQTT/device offline: แสดง last-seen และ UNKNOWN/STALE; ไม่ตีความว่า OFF.
- Command timeout: แสดง “ยังไม่ทราบผลที่อุปกรณ์” พร้อม command ID.
- AUTO unavailable: แสดง specific reason เช่น time invalid, safety input unverified, config invalid.

## Acceptance criteria

1. Unknown input ทุกตัวแสดง UNKNOWN ไม่ใช่ false/clear.
2. ทุกปุ่ม control disabled เมื่อไม่มี authenticated API/device capability หรือ safety readiness.
3. Command acceptance ไม่เปลี่ยน observed state.
4. Mobile viewport 375x812 และ desktop มี content ไม่ล้นและอ่านข้อความสำคัญได้.
5. Automated component tests ตรวจ stale/unknown/timeout/role states; keyboard/accessibility review ผ่าน.
6. หน้า current prototype อยู่ใน `client/src/pages/Home.tsx`; ไม่มี device API connection และยังเป็น view-only.
