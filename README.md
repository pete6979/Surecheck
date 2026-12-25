# BK SureCheck (Excel-first)

ระบบตรวจสอบสินค้าก่อนบรรจุและจัดส่ง Dealer/Customer โดยใช้ Excel เป็นแหล่งข้อมูลหลัก และใช้ Barcode ตรวจสินค้าจริงแบบสะสมจำนวนในอุปกรณ์เดียว

## ไฟล์หลัก

- `index.html` — แอปหลักภาษาไทย Responsive
- `manifest.json`, `service-worker.js`, `icon-192.png`, `icon-512.png` — PWA สำหรับ GitHub Pages/Android Chrome
- `vendor/xlsx.full.min.js` — SheetJS แบบ local สำหรับอ่าน `.xlsx` โดยไม่ต้องพึ่ง CDN ขณะใช้งาน

## วิธีใช้งาน

1. นำไฟล์ทั้งหมดในโฟลเดอร์นี้ขึ้น GitHub Pages โดยคงโครงสร้างโฟลเดอร์ `vendor/` และไอคอนไว้
2. เปิด URL ด้วย HTTPS แล้วเลือกเมนู **สินค้า / Barcode**
3. นำเข้า `Items (41)(1).xlsx` และ `barcode_mapping.xlsx` พร้อมกัน ระบบจะใช้ `Product SKU (Single Item)` เป็นคีย์หลัก ตรวจ SKU ซ้ำ, Barcode ซ้ำ, Barcode ที่จับคู่ไม่ได้ และจะไม่ใช้ Component SKU แทนสินค้าเดี่ยว
4. ไปที่ **ตรวจสินค้า** เลือก `Stock Movement Report (56)(3).xlsx` ระบบอ่านทุก Sheet, ใช้คอลัมน์ `DocumentNo_ItemLedgerEntry`, `OrderNo_ItemLedgerEntry`, `No_Item`, `Description_Item`, `Quantity_ItemLedgerEntry`, `BaseUnitofMeasure_Item`, `PostingDate_ItemLedgerEntry` และแยกบิลตาม DocumentNo
5. เลือกบิลจากรายการที่ระบบแยกได้ ดูตัวอย่างก่อนยืนยัน ระบบไม่ให้กรอกเลขบิลเองและไม่ให้ยืนยันเมื่อมี SKU ที่ไม่พบใน Product Master
6. ยืนยันบิล แล้วสแกนด้วยกล้องที่รองรับ `BarcodeDetector` หรือเครื่องสแกน USB/Bluetooth ที่ส่งค่าเหมือนแป้นพิมพ์แล้วกด Enter
7. ระบบแสดงสถานะครบ/ขาด/เกิน/ผิด SKU/ไม่รู้จัก Barcode, มีปุ่มย้อนสแกน และปิดบิลได้เมื่อไม่มีข้อผิดพลาดเท่านั้น

## ข้อมูลและความเป็นส่วนตัว

ข้อมูลอยู่ใน `localStorage` ของอุปกรณ์/เบราว์เซอร์นั้นเท่านั้น **ไม่มีการซิงก์ข้ามเครื่องและยังไม่ใช้ Supabase** ระบบรักษา Key เดิม `dc_products`, `dc_history`, `bksc_active_v1` และไม่ลบ `bksc_active_v2` สามารถสำรอง/กู้คืนเป็น JSON ได้จากเมนูรายงาน

## ข้อจำกัดที่ต้องทราบ

- รูปภาพ, OCR, Tesseract และ PDF-to-image ถูกนำออกจาก workflow แล้ว
- รูปแบบหัวตารางต้องตรงกับชื่อที่กำหนดหรือ alias ที่ระบบรองรับ หากชื่อหัวตารางจริงแตกต่างมาก ระบบจะแจ้งข้อผิดพลาดและต้องเพิ่ม alias ในโค้ด
- Barcode หนึ่งค่าไม่ควรซ้ำข้าม SKU ระบบจะแจ้งเตือนและไม่ผูกค่าที่ซ้ำ
- การปิดบิลจะบันทึกประวัติเฉพาะกรณีตรวจครบและไม่มี scan event ที่ผิดพลาด
- การเปิดกล้องต้องใช้ HTTPS และขึ้นกับการรองรับ `BarcodeDetector` ของเบราว์เซอร์ หากไม่รองรับให้ใช้เครื่องสแกน USB/Bluetooth
