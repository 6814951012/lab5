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
pip install requests aiohttp flask

<img width="1096" height="352" alt="Screenshot 2026-12-11 105205" src="https://github.com/user-attachments/assets/99afcd76-ec93-4ba0-a08f-afe04d126ae4" />

<img width="1919" height="1079" alt="Screenshot 2026-12-11 111530" src="https://github.com/user-attachments/assets/aefc534f-d05e-4165-bf56-6311a5848552" />

