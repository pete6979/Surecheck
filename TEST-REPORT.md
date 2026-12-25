# รายงานผลการทดสอบ BK SureCheck

วันที่จัดทำ: 25 ธันวาคม 2026

## ไฟล์จริงที่ตรวจสอบ

ได้รับและตรวจสอบไฟล์จริงครบ 3 ชุดแล้ว:

- `/home/ubuntu/upload/StockMovementReport(56).xlsx`
- `/home/ubuntu/upload/barcode_mapping.xlsx`
- `/home/ubuntu/upload/Items(41).xlsx`

## ผลตรวจ Stock Movement Report

Workbook มี 4 Sheet: `Data`, `CaptionData`, `Aggregated Metadata` และ `TranslationData` โดยข้อมูลบิลอยู่ใน `Data` ระบบอ่านได้ 10 แถว พบ 6 SKU, 5 DocumentNo, 5 OrderNo และหน่วย `PCS` ครบทุกแถว

| DocumentNo | OrderNo | จำนวนแถว | จำนวน SKU | จำนวนรวม |
|---|---|---:|---:|---:|
| TFS202611-0284 | TF202611-0284 | 1 | 1 | 60 |
| TFS202611-0285 | TF202611-0285 | 1 | 1 | 180 |
| TFS202611-0287 | TF202611-0287 | 1 | 1 | 2,160 |
| TFS202611-0288 | TF202611-0288 | 5 | 5 | 176 |
| TFS202611-0286 | TF202611-0286 | 2 | 2 | 144 |

ระบบรองรับจำนวนรูปแบบมี comma เช่น `2,160` และไม่รวมสินค้าข้าม DocumentNo

## ผลตรวจ Items Master

`Items(41).xlsx` มี 1 Sheet ชื่อ `Items` จำนวน 695 แถว x 18 คอลัมน์ โดย Header จริงใช้ `No.` เป็น SKU หลัก, `Description` เป็นชื่อสินค้า และ `Base Unit of Measure` เป็นหน่วย จึงเพิ่ม `No.` เป็น Alias ของ Product Master โดยไม่แทนที่ด้วย Component SKU

ผลตรวจพบ 694 SKU ทั้งหมด, 690 รายการข้อมูลสมบูรณ์ และ 4 รายการข้อมูลไม่ครบชื่อหรือหน่วย:

- `5`
- `FG2278`
- `MF0001`
- `MF0111`

ระบบจะแจ้งเตือนและไม่เพิ่ม 4 รายการที่ไม่สมบูรณ์เข้า Product Master ที่ใช้งานจริง

## ผลตรวจ barcode_mapping

`barcode_mapping.xlsx` มี 2 Sheet: `Sheet1` เป็น Mapping หลัก และ `Sheet2` เป็นข้อมูลคำอธิบายที่ไม่มี Header Mapping มาตรฐาน

Header จริงใน `Sheet1` ได้แก่ `Barcode1`, `Barcode2`, `Product SKU (สำหรับ Single Item)`, `Component SKU`, `Component Quantity`, `Component Name` และ `Product Name (สำหรับ Single Item)` ระบบรองรับ Header จริงนี้และรองรับ Barcode สองคอลัมน์ต่อแถว

ผลตรวจ:

- พบ 82 SKU ที่ระบุ Product SKU สำหรับ Single Item
- พบ Barcode–SKU ที่จับคู่ได้ 85 คู่ก่อนตรวจ Items
- พบ 2 SKU ที่ไม่มี Barcode: `FG0009`, `FG0010`
- พบ 880 แถวที่ไม่มี Product SKU สำหรับ Single Item ระบบข้ามและแสดงคำเตือนรวม เพื่อไม่ใช้ Component SKU แทนสินค้าเดี่ยว
- พบ Mapping อ้าง SKU ที่ไม่มีอยู่ใน Items จำนวน 3 รายการ และระบบไม่ผูกอัตโนมัติ:
  - `FG0000`
  - `10`
  - `11`
- ไม่พบ Barcode ซ้ำข้าม SKU ในคู่ที่ตรวจสอบได้

## ผล Integration Test ทั้งสามไฟล์

ทดสอบด้วย SheetJS local และ parser ใน Source Code โดยรวม Items, Barcode Mapping และ Stock Movement เข้าด้วยกันแล้ว:

- Product Master ที่ผ่าน validation: 690 SKU
- Barcode ที่ผูกเข้ากับ SKU ใน Items ได้: 82 คู่
- Stock Movement SKU ทั้ง 6 ตัวมีอยู่ใน Product Master ครบ
- Stock Movement SKU ทั้ง 6 ตัวมี Barcode ครบ:
  - `FG0077` → `8859139601327`
  - `FG0094` → `8859139601600`
  - `FG0095` → `8859139601617`
  - `FG0097` → `8859139601631`
  - `FG0110` → `8800308831656`
  - `FG0114` → `8800308832554`
- ไม่มี Stock Movement SKU ที่ขาดจาก Items
- ไม่มี Stock Movement SKU ที่ขาด Barcode
- ระบบแจ้งเตือนข้อมูลผิดปกติรวม 9 รายการเชิงกลุ่ม ได้แก่ Items ไม่ครบ 4 รายการ, Mapping อ้าง SKU ที่ไม่พบ 3 รายการ, SKU ไม่มี Barcode 1 กลุ่ม และ Component-only 1 กลุ่ม

ผล Integration Test ผ่านตามกติกาความปลอดภัยของระบบ: ข้อมูลที่จับคู่ไม่ได้ถูกแจ้งเตือนและไม่ถูกนำไปใช้แทนสินค้าเดี่ยวโดยอัตโนมัติ

## ผลตรวจ Source Code และ PWA

ระบบใช้ SheetJS local จาก `vendor/xlsx.full.min.js`, อ่านทุก Sheet, แยกบิลด้วย `DocumentNo_ItemLedgerEntry`, รวม SKU ซ้ำเฉพาะใน DocumentNo เดียวกัน, แสดงตัวอย่างก่อนยืนยัน และป้องกัน DocumentNo ซ้ำกับประวัติหรือ active bill

ระบบลบ input รูปภาพ/PDF และ workflow OCR/Tesseract/PDF.js ออกแล้ว รองรับ unknown barcode, wrong SKU, over quantity, under quantity และ undo การสแกน ปิดบิลได้เฉพาะเมื่อจำนวนครบและไม่มี event ผิดพลาด

ระบบรักษา LocalStorage keys `dc_products`, `dc_history`, `bksc_active_v1` และไม่ลบ `bksc_active_v2` มี PWA manifest, Service Worker และไอคอน 192/512 ครบ

## ข้อจำกัดการทดสอบ

การอ่านและ Integration Test ของไฟล์ Excel จริงผ่านแล้ว แต่ยังไม่ได้ทดสอบกล้อง Android/PC หรือเครื่องสแกน USB/Bluetooth รุ่นจริง จึงไม่อ้างว่าทดสอบอุปกรณ์จริงผ่านแล้ว การทดสอบอุปกรณ์ควรทำบน HTTPS GitHub Pages ด้วยอุปกรณ์ที่จะใช้งานจริง

ควรตรวจสอบกับเจ้าของข้อมูลว่ารายการ Mapping ผิดปกติ `FG0000`, `10`, `11`, รายการที่ไม่มี Barcode และ Component-only ต้องแก้ไขในต้นทางหรือไม่ ระบบตั้งใจไม่ผูกข้อมูลเหล่านี้เองเพื่อป้องกัน SKU ผิด
