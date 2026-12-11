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
```

### 2. การรันแบบฝึกหัดที่ 1 (Multithreading)

```bash
python Multithreading/Multithreading.py
```

### 3. การรันแบบฝึกหัดที่ 2 (Asynchronous)

```bash
python Asynchronous/Asynchronous.py
```

## 📷 ผลการทำงานและคำอธิบาย

### 🔴 แบบฝึกหัดที่ 1: Multithreading

เป็นการใช้ไลบรารี threading ในการเริ่มดาวน์โหลดหน้าเว็บต่างๆ พร้อมกันในเวลาเดียว โดยไม่ต้องรอให้อีกงานเสร็จสิ้นก่อน

<img width="1920" height="1039" alt="result_mt" src="https://github.com/user-attachments/assets/d1a61ceb-b871-4319-a359-8dbe39fe8196" />

**คำอธิบายภาพ:** จากภาพด้านบน จะสังเกตเห็นว่า...

### 🔵 แบบฝึกหัดที่ 2: Asynchronous Programming (Asyncio)

เป็นการพัฒนาแบบไม่ซิงโครนัส...

<img width="1920" height="1039" alt="result_async" src="https://github.com/user-attachments/assets/4ca4c186-2759-463d-9646-c0bfcfae32c2" />

**คำอธิบายภาพ:** โปรแกรมสามารถรันงานพร้อมกันได้...
