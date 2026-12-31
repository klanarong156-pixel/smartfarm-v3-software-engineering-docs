# SmartFarm V3 — Software Engineering Documentation

เอกสารชุดนี้จัดทำตามขอบเขต Software Engineering only. สถานะรายละเอียดอยู่ใน `00_AUDIT_REPORT.md`; ทุก specification เป็น baseline สำหรับ review และยังไม่ใช่การอนุมัติควบคุมอุปกรณ์หรือ deployment.

## เอกสาร 11 หัวข้อและ interface contract

1. [Source code และ software architecture audit](00_AUDIT_REPORT.md)
2. [Software architecture](01_SOFTWARE_ARCHITECTURE.md)
3. [Software requirements](02_SOFTWARE_REQUIREMENTS.md)
4. [Hardware Interface logical specification](03_INTERFACE_SPECIFICATION.md)
5. [Firmware functional specification](04_FIRMWARE_FUNCTIONAL_SPECIFICATION.md)
6. [MQTT Topic Specification](05_MQTT_TOPIC_SPECIFICATION.md)
7. [Backend/API Specification](06_BACKEND_API_SPECIFICATION.md)
8. [Database Schema](07_DATABASE_SCHEMA.md)
9. [Dashboard Functional Specification](08_DASHBOARD_FUNCTIONAL_SPECIFICATION.md)
10. [Security Specification](09_SECURITY_SPECIFICATION.md)
11. [Software Test Plan](10_SOFTWARE_TEST_PLAN.md)
12. [Implementation Roadmap](11_IMPLEMENTATION_ROADMAP.md)

มี 12 เอกสาร เพราะแยก Interface Specification ออกจาก Firmware Functional Specification ให้ชัดตามข้อกำหนด. หัวข้อหลักตามคำขอ 11 รายการครอบคลุมใน audit, requirements และ specifications ข้างต้น.

## Source-of-truth และ evidence

- Root project requirements: `../../requirements.md`
- Root project architecture: `../../architecture.md`
- Audit execution evidence: `evidence/00_AUDIT_EXECUTION.md`
- `SHA256SUMS.txt` ตรวจความครบถ้วน/ความสมบูรณ์ของเอกสารในชุดนี้; manifest ไม่รวม hash ของตัวเอง.

Phase A/B/B.1/B.2 artifacts และ source code เดิมถูกเก็บไว้. เอกสารชุดนี้ไม่อนุมัติ source implementation, commit, push, merge, hardware connection หรือ deployment.
