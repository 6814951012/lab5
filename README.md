# แบบฝึกหัด: การประมวลผลพร้อมกันในโปรแกรมเครือข่าย (Concurrent Network Programming)

**รายวิชา:** การโปรแกรมเครือข่ายคอมพิวเตอร์
**เสนอ:** อาจารย์เอ๊ะ
**จัดทำโดย:** บัณฑิตวงศ์ ดวงแก้ว รหัสนักศึกษา 6814951012

## สรุปแบบฝึกหัด
Repository นี้จัดทำขึ้นเพื่อส่งแบบฝึกหัดเรื่อง Concurrency ในเครือข่ายคอมพิวเตอร์ ประกอบไปด้วย 3 ส่วนหลัก:
1. **Multithreading** - การดาวน์โหลดข้อมูลพร้อมกันด้วยการแบ่ง Thread
2. **Asynchronous Programming** - การใช้ `asyncio` และ `aiohttp` เพื่อดึงข้อมูลแบบไม่บล็อกการทำงาน
3. **Docker & Thread Lock** - การจำลองผู้ใช้งานหลายคนที่ส่งคำขอพร้อมกันไปยัง Flask Server

## โครงสร้างโปรเจกต์
- [Multithreading](./Multithreading) : บรรจุไฟล์ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 1
- [Asynchronous](./Asynchronous) : บรรจุไฟล์ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 2
- [project](./project) : บรรจุไฟล์ Docker และ Flask Server ของตัวอย่างที่ 3

## วิธีการทดสอบและรันโปรแกรม

### 1. การติดตั้งไลบรารีที่จำเป็น
```bash
pip install requests aiohttp

<img width="1096" height="352" alt="Screenshot 2026-12-11 105205" src="https://github.com/user-attachments/assets/a2c7ea88-eedd-4035-9669-acc9afb533aa" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/7bf39e5d-51cf-452b-889a-78ba1222558c" />

