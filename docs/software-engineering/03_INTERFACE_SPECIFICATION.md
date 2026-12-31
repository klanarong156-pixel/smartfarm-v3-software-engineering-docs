# SmartFarm V3 — Software Hardware-Interface Specification

**Revision:** IF-0.1  
**สถานะ:** Draft logical contract; **Hardware Interface ยังไม่ได้รับการยืนยัน**  
**ข้อจำกัด:** เอกสารนี้กำหนดความหมายของสัญญาณให้ software เท่านั้น. ไม่ใช่วงจร, wiring, electrical drawing, voltage/current/rating, isolation หรือคำแนะนำติดตั้ง.

## วัตถุประสงค์และกติกา

Firmware รับ/ส่งเฉพาะ logical I/O contract ตามตาราง. ชื่อ pin และ polarity ใน source เป็น provisional implementation detail; ไม่ใช่หลักฐานว่าอุปกรณ์จริงมีสัญญาณนั้น. ผู้รับผิดชอบ hardware ต้องส่ง interface declaration และผลทดสอบความหมายของสัญญาณก่อนเปิด commissioning flag.

ทุก input ใช้สถานะเชิงตรรกะ `UNKNOWN`, `ASSERTED`, `CLEAR`, `INVALID`, `STALE`. ค่าที่หายไปหรือขัดแย้งต้องเป็น `UNKNOWN/INVALID`, ไม่แปลงเป็น healthy. ทุก output มีอย่างน้อย `requested`, `commanded`, `observed` แยกกัน.

## Fixed logical I/O roles

| ID | บทบาทที่ห้ามเปลี่ยน | Current source mapping | Software contract | สถานะยืนยัน |
|---|---|---|---|---|
| K1 | Pump demand | D1 / GPIO5 | Request ไปยัง pump-control interface เท่านั้น; ไม่ใช่หลักฐานปั๊มทำงาน. ค่า OFF ที่ software command ไม่ยืนยัน physical cutoff. | Mapping ใน source PASS; physical interface BLOCKED |
| K2 | Water Zone 1 demand | D5 / GPIO14 | เปิดเฉพาะเมื่อ zone 1 ได้รับอนุญาตและ state machine อนุญาต. | Source mapping PASS; hardware BLOCKED |
| K3 | Water Zone 2 demand | D6 / GPIO12 | เปิดเฉพาะเมื่อ zone 2 ได้รับอนุญาต; ห้าม K2/K3 เปิดพร้อมกัน. | Source mapping PASS; hardware BLOCKED |
| K4 | Pavilion Light demand | D7 / GPIO13 | แยกจาก irrigation state; สถานะ load ต้อง UNKNOWN หากไม่มี feedback. | Source mapping PASS; hardware BLOCKED |
| DHT11 | Air temperature / humidity | D2 / GPIO4 | ส่งค่า air temp และ relative humidity พร้อม sample time/validity. ไม่ใช่ soil sensor. | Source mapping PASS; sensor test NOT RUN |
| Pump feedback | Pump/contactor status input | D0 / GPIO16; polling ใน source | Logical values `RUNNING`, `STOPPED`, `UNKNOWN`, `INVALID`, `STALE`; เป็นสถานะ feedback เท่านั้น ไม่ใช่ flow proof. | Input role fixed; electrical interface BLOCKED |
| Overload feedback | Overload trip status input | ไม่มี pin ใน current source | `TRIPPED`, `CLEAR`, `UNKNOWN`, `INVALID`, `STALE`; unknown/trip ต้อง inhibit start. ไม่มี source input ที่ทำ role นี้อยู่. | BLOCKED |
| E-stop status | E-stop indication input | `ESTOP_FEEDBACK_PIN=-1` | `ACTIVE`, `CLEAR`, `UNKNOWN`, `INVALID`, `STALE`; software indication ไม่ใช่ emergency interruption. | BLOCKED |

Zone 3/4 เป็น future logical entities เท่านั้น. ห้าม allocate K1–K4 ใหม่หรือเปลี่ยนหน้าที่. Interface revision ใหม่ต้องบันทึก logical identity และ tests ก่อน implement.

## Input contract ที่ต้องได้รับก่อน commissioning

สำหรับแต่ละ input ผู้รับผิดชอบ hardware ต้องประกาศอย่างน้อย:

- `interfaceRevision`, logical signal ID, owner และหลักฐานอนุมัติ
- ความหมายของ CLEAR/ASSERTED และ behavior เมื่อ wire/interface เสียหรือค่าไม่แน่นอน
- การเริ่มต้น, transition, debounce/stability requirement ที่ hardware interface รับประกัน และ diagnostic coverage (ถ้ามี)
- software pin/transport mapping ที่ได้รับอนุมัติ; mapping นี้ต้องไม่ถูกคาดเดาจากค่าใน source
- ขั้นตอนตรวจรับที่ไม่ทำให้ firmware ตีความ input ที่ยังไม่ยืนยันเป็น healthy

ข้อมูล voltage, current, circuit, terminal, isolation component, cable, protection และ construction detail เป็นงานนอก software specification นี้. หาก input role ไม่มีหลักฐานที่จำเป็น ให้คง `UNKNOWN` และห้าม commissioning.

## Output semantics

Firmware ส่ง `ON_DEMAND/OFF_DEMAND` ตาม business state machine. Contract ต้องระบุผลลัพธ์ที่วัดได้จาก hardware-side acceptance โดยผู้รับผิดชอบ interface. Software ไม่รับรองว่า relay, contactor, valve, light หรือ motor เปลี่ยน state จาก GPIO demand เพียงอย่างเดียว. K1 remains a pump demand; K2/K3 remain zone demands; K4 remains pavilion-light demand.

## Fail-safe software behavior

- Missing/unverified E-stop or overload interface: irrigation start disabled; no inferred healthy state.
- Pump feedback `UNKNOWN/STALE` ก่อน start: reject start. ระหว่าง run หาก feedback หายหรือ invalid: remove K1 demand and latch software fault per firmware policy.
- Zone feedback ที่ไม่มีอยู่: report `UNKNOWN`; software command state ไม่เท่ากับ physical valve confirmation.
- E-stop asserted/unknown: remove pump command demand; never claim that hardware emergency circuit operated. Real emergency interruption remains outside this software contract.
- Power loss/reboot: outputs commanded OFF; no persisted command restoration.

## Interface acceptance gate

`IF-0.1` จะเลื่อนเป็น approved revision ได้เมื่อครบทุกข้อ: owner/hardware provider ยืนยันสัญญาณทั้งหมดที่จำเป็น, pin/transport mapping มีหลักฐาน, polarities/semantics ไม่เป็น TBD, failure states นิยาม, software simulator contract ผ่าน, และมี approval record. การเพิ่ม config boolean อย่างเดียวไม่ถือเป็น acceptance.

## Current implementation gap

`firmware/src/main.cpp` มี mapping constants สำหรับ K1–K4/DHT11/pump feedback; pump feedback เป็น plain `INPUT`. ไม่มี overload input และ E-stop pin เป็น -1. `RELAY_ACTIVE_LOW` และ `PUMP_FB_ACTIVE_LOW` ยัง provisional. ห้ามเปิด `fieldCommissioned` หรือ safety flags โดยไม่มี interface evidence.
