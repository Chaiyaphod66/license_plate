# PlateScope OCR

เว็บแอปสำหรับอ่านข้อมูลป้ายทะเบียนไทยจากภาพถ่าย ผู้ใช้สามารถเลือกไฟล์จากเครื่องหรือถ่ายภาพผ่านกล้อง แล้วให้ระบบสรุปหมายเลขทะเบียน จังหวัด ประเภทรถ ลักษณะป้าย และค่าความมั่นใจในหน้าเดียว

โปรเจกต์นี้แบ่งการทำงานออกเป็น 2 ส่วน:

- **เว็บตรวจสอบป้ายทะเบียน** — พัฒนาด้วย Flask และใช้ Gemini วิเคราะห์ภาพพร้อมบังคับรูปแบบผลลัพธ์ด้วย JSON schema
- **ชุดทดลอง YOLO** — มีสคริปต์สำหรับรวม dataset, ฝึกโมเดล และประเมินโมเดล OCR ที่จัดเก็บไว้ใน repository เดียวกัน

> โปรเจกต์นี้จัดทำเพื่อการศึกษา ผลลัพธ์เกิดจากการประเมินของโมเดล AI และอาจคลาดเคลื่อน โดยเฉพาะภาพเบลอ ป้ายเอียง แสงน้อย หรือมีวัตถุบัง ไม่ควรใช้แทนการตรวจสอบจากเอกสารหรือฐานข้อมูลทางราชการ

## ความสามารถหลัก

- อัปโหลดภาพประเภท JPG, PNG และ WEBP
- เปิดกล้องจากเบราว์เซอร์และถ่ายภาพเพื่อตรวจสอบได้ทันที
- ลดขนาดและแปลงภาพก่อนส่งไปยัง Gemini API
- อ่านเลขทะเบียนและจับคู่ชื่อจังหวัดกับรายการจังหวัดที่รองรับ
- จำแนกรูปแบบรถยนต์ส่วนบุคคล รถสาธารณะ ป้ายประมูล และรถจักรยานยนต์
- แสดงผลลัพธ์พร้อมระดับความมั่นใจ
- คืนผลจาก API ในรูปแบบ JSON ที่นำไปต่อยอดได้

## ภาพรวมการทำงาน

```text
รูปจากไฟล์หรือกล้อง
        ↓
ตรวจสอบและปรับขนาดภาพด้วย Pillow
        ↓
ส่งภาพพร้อมคำสั่งไปยัง Gemini
        ↓
ตรวจรูปแบบและปรับค่าผลลัพธ์
        ↓
แสดงเลขทะเบียน จังหวัด ประเภทรถ และความมั่นใจ
```

## เทคโนโลยีที่ใช้

- Python และ Flask
- Gemini API (`google-genai`)
- Pillow และ OpenCV
- HTML, CSS และ JavaScript
- Ultralytics YOLO สำหรับงานฝึกและทดสอบโมเดล
- YAML และ CSV สำหรับข้อมูลกำกับประเภทป้ายและจังหวัด

## เริ่มต้นใช้งานบน Windows

### 1. ดาวน์โหลดโปรเจกต์

```powershell
git clone <YOUR_REPOSITORY_URL>
cd OCR_LicensePlate
```

### 2. สร้าง virtual environment

แนะนำให้ใช้ Python 3.11 ขึ้นไป

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

หาก PowerShell ไม่อนุญาตให้ activate environment ยังสามารถใช้ Python ภายใน `.venv` โดยระบุ path ตรง ๆ ตามตัวอย่างในขั้นถัดไป

### 3. ติดตั้ง dependencies

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 4. ตั้งค่า Gemini API

สร้างไฟล์ `.env` ที่โฟลเดอร์หลักของโปรเจกต์:

```env
GEMINI_API_KEY=ใส่_api_key_ของคุณที่นี่
GEMINI_MODEL=gemini-3.1-flash-lite-preview
```

ห้ามใส่ API key จริงใน `.env.example`, README หรือไฟล์อื่นที่ถูก commit ขึ้น Git โดยไฟล์ `.env` และ `.env.local` ถูกระบุไว้ใน `.gitignore` แล้ว

### 5. เปิดเว็บแอป

```powershell
.\.venv\Scripts\python.exe app.py
```

จากนั้นเปิดเบราว์เซอร์ที่ [http://127.0.0.1:5000](http://127.0.0.1:5000)

## วิธีใช้งาน

1. เลือกโหมดอัปโหลดไฟล์หรือโหมดกล้อง
2. เลือกหรือถ่ายภาพที่มองเห็นป้ายทะเบียนชัดเจน
3. กด **เริ่มตรวจสอบ**
4. ตรวจทานเลขทะเบียน จังหวัด ประเภทรถ และค่าความมั่นใจที่ระบบแสดง

เพื่อให้ได้ผลลัพธ์ที่ดี ควรถ่ายภาพให้ป้ายอยู่ใกล้กึ่งกลางภาพ ตัวอักษรไม่เบลอ และไม่มีแสงสะท้อนปิดบังข้อความ

## API ภายใน

เว็บส่งรูปไปยัง endpoint ต่อไปนี้:

```http
POST /api/detect
Content-Type: multipart/form-data
```

ชื่อฟิลด์ไฟล์คือ `image` และผลลัพธ์มีโครงสร้างโดยประมาณดังนี้:

```json
{
  "plate_number": "กข 1234",
  "province": "กรุงเทพมหานคร",
  "vehicle_type": "รถยนต์ส่วนบุคคล",
  "plate_color": "ขาว (ส่วนบุคคล)",
  "usage": "ส่วนบุคคล",
  "confidence": 92.5
}
```

## เครื่องมือสำหรับพัฒนาโมเดล

สคริปต์กลุ่มนี้แยกจากเส้นทางการทำงานของเว็บแอป:

```powershell
# รวมชุดข้อมูลรถยนต์และรถจักรยานยนต์
.\.venv\Scripts\python.exe merge_datasets.py

# ฝึก YOLO จากค่าใน main.py
.\.venv\Scripts\python.exe main.py

# ประเมิน best.pt กับ test set
.\.venv\Scripts\python.exe test.py

# ทดลองทำนายภาพเดียวหรือทั้งโฟลเดอร์
.\.venv\Scripts\python.exe test.py --predict path\to\image.jpg

# ตรวจชื่อ class ภายในโมเดล
.\.venv\Scripts\python.exe check_vehicle_classes.py --model best.pt
```

ค่า `DEVICE = 0` ใน `main.py` และ `test.py` หมายถึงใช้ GPU ตัวแรก หากต้องการรันบน CPU ให้เปลี่ยนเป็น `DEVICE = "cpu"` ก่อน

## โครงสร้างไฟล์สำคัญ

```text
OCR_LicensePlate/
├── app.py                    # Flask app และ Gemini OCR pipeline
├── templates/index.html      # หน้าเว็บหลัก
├── static/                   # JavaScript และ CSS
├── province_map.csv          # รายการจังหวัดที่ระบบยอมรับ
├── vehicle_profiles.yaml     # ข้อมูลแสดงผลของประเภทป้าย
├── requirements.txt          # Python dependencies
├── main.py                   # สคริปต์ฝึก YOLO
├── test.py                   # ประเมินและทดลองทำนายด้วย YOLO
├── merge_datasets.py         # รวมชุดข้อมูลสำหรับการฝึก
├── check_vehicle_classes.py  # ตรวจ class ที่มีในโมเดล
└── best.pt                   # น้ำหนักโมเดลสำหรับงานทดลอง YOLO
```

โฟลเดอร์ dataset และผลลัพธ์จากการฝึกบางส่วนถูกละเว้นด้วย `.gitignore` เพราะมีขนาดใหญ่ ผู้ที่ต้องการฝึกโมเดลใหม่ต้องเตรียม dataset ให้ตรงกับ path ใน `main.py` หรือแก้ค่า path ให้เข้ากับเครื่องของตนเอง

## ข้อจำกัดที่ควรทราบ

- ต้องเชื่อมต่ออินเทอร์เน็ตเพื่อเรียก Gemini API
- ความแม่นยำขึ้นอยู่กับคุณภาพและมุมของภาพ
- ระบบไม่ได้เชื่อมต่อฐานข้อมูลทะเบียนรถของหน่วยงานรัฐ
- การอนุญาตใช้กล้องขึ้นอยู่กับเบราว์เซอร์และบริบทความปลอดภัยของหน้าเว็บ
- การเรียก API อาจมีข้อจำกัดด้านโควตาหรือค่าใช้จ่ายตามบัญชีผู้ใช้งาน

## ก่อนเผยแพร่ repository

ตรวจสอบว่าไม่มี secret หรือไฟล์ขนาดใหญ่หลุดเข้า commit:

```powershell
git status
git diff
git check-ignore .env
```

หาก repository นี้ถูก clone มาจากต้นทางอื่น ให้เปลี่ยน remote เป็น repository ของคุณก่อน push:

```powershell
git remote set-url origin <YOUR_REPOSITORY_URL>
git add README.md requirements.txt .env.example
git commit -m "docs: refresh project setup and documentation"
git push -u origin main
```

ตรวจชื่อ branch ด้วย `git branch --show-current` ก่อน push เพราะบาง repository อาจไม่ได้ใช้ชื่อ `main`

## แนวทางต่อยอด

- เพิ่มประวัติการตรวจสอบโดยไม่เก็บข้อมูลส่วนบุคคลเกินความจำเป็น
- เพิ่มชุดทดสอบสำหรับการ normalize เลขทะเบียนและจังหวัด
- แยก requirements ระหว่างเว็บแอปกับงานฝึกโมเดล
- เพิ่มตัวเลือก inference ภายในเครื่องสำหรับกรณีไม่ต้องการส่งภาพไปยัง API ภายนอก

## License

โปรเจกต์นี้จัดทำเพื่อการศึกษา โปรดเพิ่มไฟล์ `LICENSE` และกำหนดเงื่อนไขการนำไปใช้ให้ชัดเจนก่อนเผยแพร่สู่สาธารณะ
