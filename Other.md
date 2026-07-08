# Other.md

## Resume + Portfolio Website Brief

ทำเว็บ Resume + Portfolio แบบ static เพื่ออัปขึ้น GitHub Pages ได้ง่ายที่สุด

## เป้าหมาย

- เป็นหน้าเว็บแนะนำตัวสำหรับสมัครงานหรือส่งให้ลูกค้า
- โหลดเร็ว ดูง่าย ทั้งมือถือและ desktop
- แก้ไขข้อมูลเองได้ง่าย
- ไม่ต้องมี backend
- ไม่ต้องมีระบบ login

## โครงไฟล์แนะนำ

```text
.
├── index.html
├── styles.css
├── script.js
├── assets/
│   ├── profile.jpg
│   ├── resume.pdf
│   └── projects/
└── README.md
```

`script.js` ใช้เฉพาะถ้าต้องมีเมนูมือถือ ปุ่มเปลี่ยนธีม หรือ interaction เล็ก ๆ

## หน้าเว็บควรมี

- Hero: ชื่อ, ตำแหน่ง, คำแนะนำตัวสั้น ๆ, ปุ่มดาวน์โหลด resume, link GitHub/LinkedIn/email
- About: สรุปตัวตนและแนวงาน
- Skills: ภาษา, framework, tools, database, cloud หรืออื่น ๆ
- Experience: งาน/ฝึกงาน/ฟรีแลนซ์ เรียงจากล่าสุด
- Projects: 3-6 โปรเจกต์เด่น พร้อม link repository หรือ live demo
- Education: วุฒิ, สถาบัน, ปี
- Contact: email, phone ถ้าต้องการ, social links

## Style ที่แนะนำ

Direction ปัจจุบัน: Business / Minimal / Clean typography

- สีหลัก: ขาว, เทา, ดำ
- สี accent: น้ำเงิน
- เน้นตัวหนังสือและข้อมูลมากกว่ารูปภาพ
- ใช้ spacing เยอะพอให้อ่านง่าย
- ไม่ใช้ animation เยอะ
- ไม่ใช้ dependency ถ้า HTML + CSS ทำได้พอ

- พื้นหลังสว่าง ตัวอักษรเข้ม อ่านง่าย
- ใช้สี accent แค่ 1-2 สี
- layout กว้างประมาณ `960px` ถึง `1120px`
- card ใช้เฉพาะ project หรือ experience item
- ไม่ต้องทำ animation เยอะ

## GitHub Pages Checklist

- สร้าง `README.md` อธิบายโปรเจกต์สั้น ๆ
- ใส่ screenshot หน้าเว็บถ้ามี
- ตรวจว่า link ทุกอันกดได้
- ตรวจ responsive บนมือถือ
- Push โค้ดขึ้น GitHub
- เปิด GitHub Pages จาก branch หลัก และเลือก root folder

## ข้อมูลที่ต้องเตรียม

- ชื่อเต็ม
- ตำแหน่งที่ต้องการสมัคร
- รูป profile ถ้าจะใช้
- Resume PDF
- Email และ social links
- ประสบการณ์ทำงาน
- รายชื่อโปรเจกต์พร้อมคำอธิบาย
- Skills ที่อยากโชว์

## เวอร์ชันแรกที่พอขึ้น GitHub Pages ได้

ทำแค่ `index.html` + `styles.css` ก่อนก็พอ

เพิ่ม `script.js` ทีหลังเมื่อมี interaction ที่จำเป็นจริง ๆ

## Task ถัดไป

- อัปเว็บ Resume + Portfolio ขึ้น GitHub และเปิด GitHub Pages
