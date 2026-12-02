# PM2.5 Explorer

ระบบสำรวจคุณภาพอากาศ PM2.5 ของประเทศไทย (รายวิชา 1145100 Data Science Toolbox)

## วิธีติดตั้ง

```bash
conda env create -f environment.yml
```

## ผู้จัดทำ

รัชชานนท์ รื่นจิตต์ 67114540446

## แหล่งข้อมูล

- **Air4Thai** โดยกรมควบคุมมลพิษ (Pollution Control Department: PCD) — https://air4thai.pcd.go.th/
- Endpoint ที่ใช้: `https://air4thai.pcd.go.th/services/getNewAQI_JSON.php` (ไม่ต้องใช้ API key)
- ดึงด้วย `src/fetch_air4thai.py` ระบุ User-Agent ของโครงการ มี timeout และ retry เฉพาะ Connection Error, Timeout และ HTTP 429/5xx
- ไฟล์ JSON ดิบเก็บใน `data/raw/` ในเครื่องเท่านั้น ไม่ commit ขึ้น Git
- **ผลตรวจ robots.txt (2026-11-28):** `https://air4thai.pcd.go.th/robots.txt` ตอบ 404 Not Found (ไม่มีไฟล์) ซึ่งไม่ได้แปลว่าดึงข้อมูลได้โดยไม่มีข้อจำกัด
- **เงื่อนไขการใช้งาน:** ไม่พบหน้าเงื่อนไขการใช้งานที่ระบุชัดเจนสำหรับ endpoint นี้ จึงใช้เพื่อการศึกษา ไม่บิดเบือนข้อมูล และจำกัดความถี่การเรียกใช้
- **การอ้างอิง:** ที่มาข้อมูล: กรมควบคุมมลพิษ, Air4Thai (air4thai.pcd.go.th), ดึงข้อมูลเมื่อ [วันที่ เวลา]
## ฐานข้อมูล DuckDB

- โหลดข้อมูล: `python src/load_duckdb.py --sample` (ข้อมูลย้อนหลังและ raw) หรือ `python src/load_duckdb.py` (เฉพาะ raw)
- ฐานข้อมูลอยู่ที่ `data/pm25.duckdb` ไม่ commit ขึ้น Git
- การแบ่งภาค: ใช้ 6 ภาคตามราชบัณฑิตยสถาน ตาราง mapping อยู่ที่ `src/province_region.csv`