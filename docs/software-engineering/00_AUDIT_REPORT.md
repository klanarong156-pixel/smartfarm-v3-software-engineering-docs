# SmartFarm สวนลุงนะ V3 — Software Audit Report

**วันที่ตรวจ:** 2027-01-01 (Asia/Bangkok)  
**สถานะรวม:** **PARTIAL PASS** สำหรับ static audit และ build/test checks; **BLOCKED** สำหรับการควบคุมอุปกรณ์จริง, safety interface, local operation, MQTT, backend integration และ production readiness  
**ขอบเขต:** Software Engineering เท่านั้น. ไม่มีการออกแบบวงจร/ไฟฟ้า, เลือกอุปกรณ์ไฟฟ้า, ติดตั้ง, ทดสอบโหลด หรือเชื่อม production service.

## ผลตรวจแยกตามหัวข้อ

| หัวข้อ | สถานะ | หลักฐาน/ข้อสังเกต |
|---|---|---|
| Relay mapping | **PASS — source contract only** | `firmware/src/main.cpp:14-19` ตรงกับ K1 pump demand, K2 Zone 1, K3 Zone 2, K4 pavilion light, DHT11 และ pump feedback. ไม่ใช่การยืนยัน pin/วงจรที่ติดตั้งจริง. |
| Firmware boot/output | **PARTIAL PASS** | Source สั่งระดับ OFF ก่อนตั้ง output และเรียก `allSafeOutputs()` (`main.cpp:90-103, 351-369`). ยังไม่มี reset/boot bench test; polarity เป็น provisional. |
| Irrigation state machine | **PARTIAL PASS** | มี valve settle 3 วินาที, start/stop feedback timeout 10 วินาที และ cooldown 30 วินาที (`main.cpp:27-30, 244-312`). ยังไม่มี simulation/hardware test และไม่มี local/AUTO caller. |
| Safety input readiness | **BLOCKED** | `ESTOP_FEEDBACK_PIN=-1` (`main.cpp:26`) ทำให้ `emergencyInputHealthy()` เป็น false; ไม่มี overload pin/input implementation. Config flags เริ่ม false. Firmware จึงไม่อนุญาตให้ irrigation พร้อมทำงานใน configuration ปัจจุบัน. |
| AUTO/MANUAL | **BLOCKED** | มี enum และ AUTO time gate ใน `requestIrrigation()` แต่ไม่มี scheduler, mode-change handler หรือ code path ที่เรียก request function (`main.cpp:62-68, 228-242`). |
| Trusted time | **PARTIAL PASS** | AUTO request ตรวจ `TIME_VALID`; แต่การตัดสิน valid ใช้ epoch threshold และไม่มี freshness/age expiry policy ที่ครบ (`main.cpp:196-218`). ไม่มี schedule ที่ใช้งานได้. |
| Local/AP control | **BLOCKED** | ตั้งค่า AP ได้เมื่อมี SSID/password (`main.cpp:180-194`) แต่ไม่มี HTTP/UI/control handler. Wi-Fi/AP ไม่ได้ทำให้เกิด local control. |
| MQTT/EMQX | **BLOCKED** | สร้าง TLS/MQTT client และตั้ง trust anchor แต่ไม่พบ `mqtt.connect()`, `subscribe()` หรือ `publish()`; source ระบุปิด command path (`main.cpp:329-349`). ไม่มี broker integration test. |
| Backend/API/Database | **BLOCKED สำหรับ SmartFarm features** | `server/routers.ts` มี system/auth `me/logout`; ไม่มี device, telemetry, command, event หรือ schedule API. `drizzle/schema.ts` มี `users` table เท่านั้น. |
| Dashboard | **PARTIAL PASS** | `client/src/pages/Home.tsx` แสดง UNKNOWN/disconnected, คำเตือน E-stop และปิดปุ่มควบคุม. ไม่มี API/telemetry. หน้าเป็น prototype ไม่ใช่ control system. |
| Security | **PARTIAL PASS** | มี generic OAuth/session scaffolding และ UI ไม่เก็บ MQTT credentials; ยังไม่มี device identity, device ACL, command auth/expiry/dedup, local AP auth หรือ SmartFarm authorization. |
| Tests/CI | **PARTIAL PASS** | `pnpm check`, `pnpm test` และ PlatformIO build ผ่าน; ไม่มี firmware simulation suite หรือ Dashboard test ที่ค้นพบใน checkout. ไม่มี `.github/workflows/`. |
| Deployment/cost | **BLOCKED** | มี Dockerfile และ build scripts แต่ไม่มี SmartFarm deployment target/cost approval/free-tier validation. ห้ามเพิ่มบริการเสียเงินโดยไม่มีอนุมัติ. |

## รายละเอียด source ที่มีผลต่อข้อกำหนด

- `RELAY_ACTIVE_LOW=true` และ `PUMP_FB_ACTIVE_LOW=true` เป็นค่าชั่วคราว ไม่ใช่ hardware fact. Pump feedback ใช้ GPIO16 แบบ `INPUT`; electrical interface และ polarity ยังไม่ยืนยัน.
- `FAULT_OVERLOAD` มี enum แต่ไม่มี overload input ที่อ่านจากอุปกรณ์. E-stop status ไม่มี pin ที่อนุมัติ.
- Config example ตั้ง commissioning flags เป็น `false` และ `maxRunSeconds` เป็น `0`. Source ปฏิเสธ config ที่ runtime limit เป็นศูนย์.
- `DHT_STALE_MS` ถูกกำหนด แต่ไม่มี stale transition ที่ใช้งาน; DHT11 อ่านอุณหภูมิ/ความชื้นอากาศเท่านั้น.
- `logEvent()` เขียน JSON line ไป Serial เท่านั้น. ไม่มี persistent device event store.
- Relay K4 มี output demand แต่ไม่มี local UI/API สั่งไฟ. Pump/zone output state ไม่ใช่หลักฐานโหลดทำงาน.
- Dashboard ระบุปั๊ม “2 HP” จากข้อมูลโครงการเดิม แม้ยังไม่มี owner-submitted nameplate; ห้ามแสดงเป็นค่าติดตั้งที่ยืนยันแล้ว.

## Software architecture ที่ตรวจพบ

Repository เป็น Web project ที่มี React/Vite client, Express/tRPC server scaffold, OAuth/session code, Drizzle/MySQL user schema และ ESP8266 firmware prototype. สถาปัตยกรรมนี้ยังไม่มี SmartFarm device/API/database/MQTT integration. `architecture.md` เดิมระบุว่าไม่มี application server/database/auth backend ที่ provisioned ซึ่งต้องแยกความหมายระหว่าง scaffold ใน source กับ service ที่ deploy/provision จริง.

## Verification ที่รันซ้ำ

| คำสั่ง | ผล | ขอบเขตของผล |
|---|---|---|
| `pnpm check` | **PASS** | TypeScript check ของ repository. |
| `pnpm test` | **PASS — 7 files / 123 tests** | เป็น suite ฝั่ง `server/**/*.test.ts` และ `*.spec.ts` ตาม `vitest.config.ts`; ไม่ได้ทดสอบ SmartFarm firmware/device logic. |
| `pnpm build:static` | **PASS** | Vite bundle สำเร็จ. มี warning เดิม: `/api/platform/config.js` ไม่มี `type="module"`. |
| `/tmp/smartfarm-pio-venv/bin/pio run` | **PASS** | NodeMCU V2 target; RAM 30,320/81,920 (37.0%), flash 425,743/1,044,464 (40.8%). Compile ไม่ใช่ simulation หรือ hardware validation. |
| `git diff --check` | **PASS** | ตรวจ tracked diff ที่มีอยู่ก่อนงานนี้. |

ไม่มีการทดสอบอุปกรณ์จริง, reset/boot, relay, E-stop, overload, AP, MQTT broker, API integration, simulation หรือ field operation.

## Git baseline และการคุ้มครองงานเดิม

เริ่มตรวจที่ `/home/ubuntu/smartfarm`, branch `coord/smartfarm/integration`, HEAD `564629bcd1126c4424dbbc1eaacf7a7203ab48bd`, ตรงกับ remote branch. มีไฟล์ tracked modified 11 รายการและ untracked 94 รายการอยู่ก่อนงานนี้ รวม Phase A/B.1/B.2 artifacts และ `firmware/src/main.cpp`. ไม่มี merge/rebase/cherry-pick marker. ไม่ pull, switch branch, reset, discard, commit, push, merge หรือ deploy. ผล PlatformIO build ที่สร้าง `firmware/.pio/` ถูกลบหลังตรวจ เพราะเป็น artifact ที่งาน audit นี้สร้างขึ้นเอง.

## ข้อสรุปสำหรับการตัดสินใจ

Source เป็น prototype ที่มี safety-oriented gates บางส่วน แต่ยังไม่พร้อมควบคุมอุปกรณ์จริง. เอกสารชุดใหม่นี้กำหนด contract และ roadmap เท่านั้น. การพัฒนา source, integration, hardware connection และ deployment เป็นงานขั้นถัดไปแยกต่างหาก. สถานะ Hardware Interface ยังไม่ยืนยันตาม Phase B.2; software ห้ามเปิดการทำงานโดยอาศัย safety flags ที่ไม่มีหลักฐานจริง.

## หลักฐานอ้างอิง

- `firmware/src/main.cpp`, `firmware/device.example.json`, `firmware/platformio.ini`
- `client/src/pages/Home.tsx`, `client/src/index.css`, `vitest.config.ts`, `package.json`
- `server/routers.ts`, `drizzle/schema.ts`, `server/db.ts`
- `architecture.md`, `requirements.md`, `02_HARDWARE_IO_SPECIFICATION.md`, `05_FIRMWARE_FUNCTIONAL_SPECIFICATION.md`, `07_MQTT_TOPIC_SPECIFICATION.md`, `08_MQTT_SECURITY_SPECIFICATION.md`, `09_DASHBOARD_SPECIFICATION.md`, `11_TEST_PLAN.md`
- Phase B.2 owner-data status: `docs/phase-b2/PHASE-B2-OWNER-DATA-COLLECTION-STATUS.md` (owner data WAITING; hardware verification/final electrical design BLOCKED)
