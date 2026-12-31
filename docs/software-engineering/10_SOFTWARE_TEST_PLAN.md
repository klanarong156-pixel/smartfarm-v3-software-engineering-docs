# SmartFarm V3 — Software Test Plan

**Revision:** TEST-1.0  
**สถานะ:** Test strategy ready for implementation; current product logic tests mostly NOT RUN/BLOCKED.  
**Safety boundary:** software simulation ไม่แทน hardware/electrical validation.

## Test layers

1. **Static/compile:** TypeScript check, firmware compile, schema/lint/security scans.
2. **Unit:** state machine, interlocks, time validity, config validation, freshness, command parser, dedup, API authorization.
3. **Deterministic simulation:** fake clock, fake I/O, simulated feedback, reset at every state, network/broker faults. ห้ามต่อ actuator จริง.
4. **Integration:** API/database ใน isolated environment, MQTT test broker, device/backend contract fixtures, Dashboard API states.
5. **Hardware/interface acceptance:** แยก test record หลัง Interface Specification ได้รับการยืนยันและมีผู้รับผิดชอบที่เหมาะสมอนุมัติ. ไม่รวมอยู่ในผล software tests.

## Mandatory invariants

- K1–K4 mapping ไม่เปลี่ยน.
- K2 และ K3 ไม่ ON พร้อมกัน.
- Pump demand ไม่ ON หากไม่มี valid single-zone state.
- Unknown/stale/unverified safety input ปฏิเสธ irrigation.
- AUTO ปฏิเสธเมื่อ time invalid/stale; MANUAL/local safe path ไม่พึ่ง WAN.
- Reboot ในทุก state ไม่ restore/replay ON; ไม่มี auto-restart.
- Duplicate command ไม่ execute ซ้ำ; retained/expired/wrong-device commands ไม่เปลี่ยน outputs.
- UI ไม่เปลี่ยน observed state จาก click/ACK alone; unknown ไม่ถูกตีความเป็น OFF.
- Hardware E-stop path ไม่ถูกอ้างว่า test ผ่านจาก simulation.

## Test matrix

| ID | Layer | Scenario | Expected | Current status |
|---|---|---|---|---|
| ST-01 | Static | Fixed mapping scan | K1–K4 functions unchanged | **PASS** source review; physical mapping not tested |
| ST-02 | Firmware compile | Compile current target | Build succeeds | **PASS** current audit build |
| ST-03 | Unit/simulation | Single-zone sequence and interlocks | Only one zone, pump requires zone | **NOT RUN**; no product harness |
| ST-04 | Simulation | Missing E-stop/overload interface | Start rejected; unknown remains unknown | **BLOCKED** current input mapping absent |
| ST-05 | Simulation | Cold boot/clock invalid/stale | AUTO inhibited | **NOT RUN**; no scheduler/fake clock harness |
| ST-06 | Simulation | Reset at every state | Outputs OFF; no auto-restart/replay | **NOT RUN** |
| ST-07 | MQTT integration | Retained/duplicate/expired/replay/wrong-device | Reject without output transition | **BLOCKED** no command adapter/broker test |
| ST-08 | API integration | Viewer attempts command; operator cross-device | 403/denied, no command created | **BLOCKED** no SmartFarm routes/RBAC |
| ST-09 | Database integration | Duplicate events/idempotent command | one logical record/result | **BLOCKED** no SmartFarm schema |
| ST-10 | Dashboard | Unknown/stale/timeout/ACK | truthful state and disabled controls | **PARTIAL** source prototype only; no test in current checkout |
| ST-11 | Local resilience | WAN/MQTT disconnected | local control/stop still available | **BLOCKED** local control handler absent |
| ST-12 | Security | secret scan and role authorization | no secret leaks; least privilege | **PARTIAL/BLOCKED** generic auth tests exist; product paths absent |
| ST-13 | Hardware acceptance | E-stop/overload/boot polarity | hardware-side acceptance evidence | **NOT RUN/BLOCKED** outside software audit and interface unconfirmed |

## Commands run during audit

- `pnpm check` — **PASS**.
- `pnpm test` — **PASS, 7 files / 123 tests**; `vitest.config.ts` includes server tests only.
- `pnpm build:static` — **PASS** with existing Vite warning for `/api/platform/config.js` script tag lacking `type="module"`.
- `/tmp/smartfarm-pio-venv/bin/pio run` — **PASS** compile for current target; RAM 37.0%, flash 40.8%. Not a simulation/device test.
- `git diff --check` — **PASS** for tracked pre-existing changes.

No Dashboard tests were found in current checkout. The owner-provided worker update describes a separate Dashboard test branch, but that test is not present in this current repository snapshot and is not counted as a local pass.

## Test reporting rules

Record test ID, software revision, environment, command/fixture, result, timestamp, logs, and limitations. Use `PASS` only for executed test objective; `PARTIAL PASS` for source-level evidence with runtime gap; `BLOCKED` where prerequisite absent; `NOT RUN` for not executed. Never merge simulation and hardware results into one status. No production deployment test is authorized here.
