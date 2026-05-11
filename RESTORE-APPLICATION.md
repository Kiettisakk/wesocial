# การนำส่วน APPLICATION กลับมาแสดงผล

เอกสารนี้บันทึกวิธีการนำส่วนของ **APPLICATION** กลับมาแสดงบนหน้าเว็บไซต์ `wesocial` หากในอนาคตมีหน้าเว็บสำหรับ Application พร้อมใช้งานแล้ว

## 1. นำเมนู APPLICATION กลับมาแสดงบน Navigation Bar

ไฟล์ที่ต้องแก้ไข (ทั้งหมด 7 ไฟล์):
- `index.html`
- `social-fb.html`
- `social-ig.html`
- `social-th.html`
- `social-tt.html`
- `social-tw.html`
- `social-yt.html`

**วิธีทำ:**
ค้นหาบรรทัดโค้ดดังต่อไปนี้:
```html
<li style="display:none;"><a href="wesocial.html#application_section">APPLICATION</a></li>
```

แก้ไขโดยการลบ `style="display:none;"` ออก เพื่อให้โค้ดกลับมาเป็นแบบเดิม:
```html
<li><a href="wesocial.html#application_section">APPLICATION</a></li>
```
*(หมายเหตุ: โค้ดนี้จะพบอยู่ 2 จุดในแต่ละไฟล์ คือสำหรับเมนูบน Desktop และ Mobile)*

---

## 2. นำ Section APPLICATION กลับมาแสดงผลบนหน้าแรก

ไฟล์ที่ต้องแก้ไข:
- `index.html`

**วิธีทำ:**
ค้นหาบรรทัดโค้ดที่มีหน้าตาดังนี้ (บริเวณประมาณบรรทัดที่ 384-389):
```html
<div id="application_section" class="application" style="width: 100%; display: none;">
```

แก้ไขโดยการลบ `display: none;` ออก เพื่อให้โค้ดกลับมาเป็นแบบเดิม:
```html
<div id="application_section" class="application" style="width: 100%;">
```

เมื่อทำการแก้ไขตามขั้นตอนนี้ครบถ้วน หน้าเว็บของคุณก็จะกลับมาแสดงเมนูและเนื้อหาส่วน APPLICATION ได้อย่างสมบูรณ์ครับ
