# แบบฝึกหัด: การประมวลผลพร้อมกันในโปรแกรมเครือข่าย (Concurrent Network Programming)

รายวิชา: โปรแกราเครือข่าย
เสนอ: อาจารย์ศิวกุล คุณสุข
จัดทำโดย: นายพีรพัฒน์ พร้อมพงษา รหัสนักศึกษา 6714952009

---

## 📌 สรุปแบบฝึกหัด
Repository นี้จัดทำขึ้นเพื่อส่งแบบฝึกหัดเรื่อง Concurrency ในเครือข่ายคอมพิวเตอร์ ประกอบไปด้วย 2 ส่วนหลักคือ:
1. **Multithreading** - การดาวน์โหลดข้อมูลพร้อมกันด้วยการแบ่ง Thread
2. **Asynchronous Programming** - การใช้ `asyncio` และ `aiohttp` เพื่อดึงข้อมูลแบบไม่บล็อกการทำงาน (Non-blocking I/O)

---

## 📁 โครงสร้างโปรเจกต์
- [📂 Multithreading](./Multithreading) : บรรจุไฟล์ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 1
- [📂 Asynchronous](./Asynchronous) : บรรจุไฟล์ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 2

---

## ⚙️ วิธีการทดสอบและรันโปรแกรม

### 1. การติดตั้งไลบรารีที่จำเป็น
```bash
# ติดตั้งสำหรับการทดสอบ Multithreading
pip install requests

# ติดตั้งสำหรับการทดสอบ Asynchronous
pip install aiohttp
2. การรันแบบฝึกหัดที่ 1 (Multithreading)
python Multithreading/Multithreading.py
3. การรันแบบฝึกหัดที่ 2 (Asynchronous)
python Asynchronous/Asynchronous.py
📸 ผลการทำงานและคำอธิบาย
🔴 แบบฝึกหัดที่ 1: Multithreading
เป็นการใช้ไลบรารี threading ในการเริ่มดาวน์โหลดหน้าเว็บต่างๆ พร้อมกันในเวลาเดียว โดยไม่ต้องรอให้อีกงานเสร็จสิ้นก่อน

<img width="1920" height="1039" alt="result_mt" src="https://github.com/user-attachments/assets/b2fa8cef-fb40-4aa8-bedc-28275fe4d62f" />

คำอธิบายภาพ: จากภาพด้านบน จะสังเกตเห็นว่าการพิมพ์ข้อความ Starting download สำหรับทุก URL เกิดขึ้นไล่เลี่ยกันทันที ซึ่งแสดงให้เห็นว่า Threads ได้ทำหน้าที่ทำงานขนานกันไปพร้อมๆ กัน

🔵 แบบฝึกหัดที่ 2: Asynchronous Programming (Asyncio)
เป็นการพัฒนาแบบไม่ซิงโครนัส โดยการนำไลบรารี asyncio และ aiohttp เข้ามาช่วยจัดการงานที่ต้องรอข้อมูลเครือข่ายโดยใช้ทรัพยากรระบบน้อยกว่าการใช้ Thread

<img width="1920" height="1039" alt="result_async" src="https://github.com/user-attachments/assets/2258d849-ffea-48b3-9699-9813f1cfaa5f" />

คำอธิบายภาพ: โปรแกรมสามารถรันงานพร้อมกันได้โดยทำงานภายใต้ Event Loop ตัวเดียว ช่วยลดภาระการจัดสรรหน่วยความจำและ CPU ประสิทธิภาพสูงกว่าในการทำงานระดับที่ปริมาณ connection สูง
