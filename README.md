# สแกน QR บนคอม (QR Scanner for Desktop)

เว็บแอปสแกน QR code บนคอมพิวเตอร์ ทำงานในเบราว์เซอร์ทั้งหมด ไม่ส่งรูปขึ้นเซิร์ฟเวอร์

A browser-based QR code scanner for desktop. Everything runs locally in the browser — images are never uploaded.

![Scanner](image/scanner_UI.png)

## วิธีใช้

1. แคปหน้าจอรอบ QR code
   - Windows: `Win` + `Shift` + `S`
   - macOS: `⌘` + `Ctrl` + `Shift` + `4`
2. เปิดหน้าเว็บแล้วกด `Ctrl` + `V`
3. คัดลอกข้อความ หรือกด "เปิดลิงก์" ถ้า QR เป็น URL

หรือจะลากรูปมาวาง / คลิกเลือกไฟล์ก็ได้

**ปุ่มอื่น ๆ**
- **เปิดกล้อง** — สแกนสดจากเว็บแคม ส่อง QR ให้กล้องแล้วอ่านอัตโนมัติ
- **สแกนหน้าจอ** — เลือกหน้าจอ / หน้าต่าง / แท็บ แล้วแอปจะจับภาพหนึ่งเฟรมไปสแกน

> กล้องและการจับภาพหน้าจอต้องเปิดผ่าน `https://` (เช่น GitHub Pages) หรือ `http://localhost` และต้องกดอนุญาตสิทธิ์ในเบราว์เซอร์

## ฟีเจอร์

- สแกนสดจากเว็บแคม และจับภาพหน้าจอแล้วสแกน
- วางภาพจากคลิปบอร์ด (Ctrl+V), ลากวาง, เลือกหลายไฟล์
- ตีกรอบตำแหน่ง QR บนภาพ
- อ่าน QR หลายอันในภาพเดียว (เบราว์เซอร์ที่รองรับ `BarcodeDetector` เช่น Chrome / Edge)
- ปุ่มคัดลอก และเปิดลิงก์
- ประวัติการสแกน 30 รายการล่าสุด (เก็บใน `localStorage` ของเบราว์เซอร์)
- รองรับโหมดสว่าง / มืด

## เทคโนโลยี

- HTML / CSS / JavaScript ล้วน ไฟล์เดียว (`index.html`)
- [jsQR](https://github.com/cozmo/jsQR) สำหรับถอดรหัส QR
- Web API `BarcodeDetector` (ถ้าเบราว์เซอร์มี)

## รันบนเครื่อง

เปิดไฟล์ `index.html` ในเบราว์เซอร์ได้เลย หรือ

```bash
python -m http.server 8000
# แล้วเปิด http://localhost:8000
```
