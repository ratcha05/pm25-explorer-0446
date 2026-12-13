| วันที่ | ใช้ AI ช่วยเรื่องอะไร | เครื่องมือ | ตรวจสอบผลอย่างไร |
|---|---|---|---|
## สัปดาห์ที่ 2
- ใช้ AI (Gemini / ChatGPT) ช่วยอธิบายขั้นตอนการสำรวจโครงสร้างข้อมูล JSON และช่วยจัดโครงสร้างคำถามเชิงวิเคราะห์ส่วนที่ 2 (`[data-driven]`) โดยตรวจสอบและเลือกประเด็นจากผลลัพธ์การรันโค้ดด้วยตนเอง

## 2026-11-29 (Lab 3)

- เครื่องมือ: Claude
- ใช้ช่วย: แก้ปัญหา Python environment, ย้ายการเรียก truststore ไปก่อน import requests, ร่างข้อความหัวข้อแหล่งข้อมูลใน README.md และแนะนำคำสั่ง Git
- การตรวจสอบ: รัน `python src/fetch_air4thai.py` สำเร็จ ได้ข้อมูล 181 สถานี
## 2026-12-02 (Lab 4)

- เครื่องมือ: Claude
- ใช้ช่วย: อธิบายขั้นตอนแล็บ, สร้างโค้ด mapping จังหวัด → ภาค, แก้ load_duckdb.py (ชื่อไฟล์ raw และชื่อจังหวัด), ร่าง SQL และคำอธิบายผลใน notebook, ร่างข้อความใน README.md
- การตรวจสอบ: รันโหลด --sample ซ้ำได้ 333704 แถวเท่าเดิม, หลังดึงเพิ่มได้ 333881 แถว, แถวซ้ำ = 0, สถานีไม่มีภาค = 0, notebook รันผ่านด้วย nbconvert และอ่าน Parquet กลับได้ 333881 แถว

## 2026-12-14 (Lab 5)

- เครื่องมือ: Gemini (Antigravity)
- ใช้ช่วย: ตรวจประวัติ Git กันข้อมูลหลุด, อัปเดต `src/load_duckdb.py` (แยกตาราง `aqi_latest`, แก้ชื่อจังหวัดด้วย `to_province()`/`PROVINCE_ALIASES`, สร้าง view `daily_pm25`), ร่างและรัน `notebooks/05_wrangling.ipynb`, และปรับ `questions.md` เพิ่มส่วนช่วงสำรวจ/เกณฑ์ความครบถ้วน Lab 5
- การตรวจสอบ: รัน `python src/load_duckdb.py --sample` สองครั้งได้จำนวนแถวเท่าเดิม (`measurements` 333,216, `daily_pm25` 13,884, `aqi_latest` 843, `no_region` 0), จำลองเกณฑ์ sample-only และ raw-sample (`aqi_latest` 178 แถว), และรัน `notebooks/05_wrangling.ipynb` ครบทุก cell ผ่าน `nbconvert` สร้าง `daily_explore.parquet` `(10858, 10)` สำเร็จ
