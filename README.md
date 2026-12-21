# GreenPulse — 3D Smart Automatic Plant Watering System

เว็บแอปเพื่อการเรียนรู้ Smart Farm และ IoT พัฒนาด้วย HTML5, CSS3, JavaScript, Three.js และ Chart.js

## เริ่มใช้งาน
1. ดาวน์โหลดหรือ clone repository
2. เปิด `index.html` ด้วยเบราว์เซอร์ หรือใช้ VS Code Live Server
3. ต้องเชื่อมต่ออินเทอร์เน็ตเพื่อโหลด Three.js, Chart.js และ Google Fonts จาก CDN

## ความสามารถ
- สวนจำลอง 3 มิติ เลือกต้นไม้ หมุน/ซูม และสลับ Top/Isometric
- เซนเซอร์ความชื้นจำลอง 12 ต้น แบ่ง 4 โซน
- AUTO/MANUAL, ปั๊มน้ำ, สปริงเกอร์รายโซน และ Emergency Stop
- ตั้งตารางรดน้ำรายวัน
- Dashboard, กราฟ, ประวัติ และส่งออก CSV
- บันทึกค่าพื้นฐานใน LocalStorage

## ข้อจำกัดด้านความปลอดภัย
**ระบบนี้เป็น Simulation เท่านั้น** ไม่ได้เชื่อมต่อ ESP32, รีเลย์, ปั๊มน้ำ หรือวาล์วจริง ปุ่มควบคุมเปลี่ยนเฉพาะสถานะจำลองบนหน้าเว็บ ห้ามต่ออุปกรณ์จริงโดยอาศัย UI นี้โดยตรง

## แนวทางต่อยอด IoT
แยกชั้น `SensorProvider` และ `ActuatorProvider` ออกจาก UI ก่อนเชื่อม ESP32 ผ่าน MQTT โดยควรมี:
- MQTT over TLS และการยืนยันตัวตน
- ตรวจสอบระดับน้ำและ timeout ก่อนสั่งปั๊ม
- watchdog, manual override และ emergency stop ฝั่งฮาร์ดแวร์
- จำกัดเวลาการทำงานและบันทึกเหตุการณ์ฝั่ง server

ตัวอย่าง topic:
- `greenpulse/zone/A/moisture`
- `greenpulse/zone/A/valve/set`
- `greenpulse/pump/set`
- `greenpulse/tank/level`

## โครงสร้าง
- `index.html` — โครงหน้าเว็บ
- `styles.css` — UI responsive
- `app.js` — สวน 3D, simulation, controls, charts และ local storage

## License
MIT
