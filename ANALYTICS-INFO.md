# ข้อมูลการติดตั้งระบบเก็บสถิติ (Analytics & Tracking)

เอกสารนี้ใช้สำหรับบันทึกรูปแบบการทำงานของการเก็บสถิติผู้เข้าชมเว็บไซต์ (Tracking Stats) ภายในโปรเจกต์ `wesocial`

## 1. Truehits (การยุบรวมสถิติเป็นหน้าเดียว)

ปัจจุบันโค้ด Truehits ที่ถูกติดตั้งไว้ใน **ทุกหน้าเพจ (.html)** จะถูกกำหนดค่าให้ส่งข้อมูลการเข้าชมไปรวมกันที่ชื่อหน้าเดียวทั้งหมด เพื่อให้ง่ายต่อการดูยอดรวมของผู้ที่เข้ามาหน้า Social Landing Page

**โค้ดที่ตั้งค่าไว้ (เหมือนกันทุกหน้า):**
```html
<script type="text/javascript"> __th_page = "sociallandingpage";</script>
<script type="text/javascript" src="//lvs.truehits.in.th/datasecure/p0027095.js"></script>
```

- **ID ของโปรเจกต์:** `p0027095`
- **ชื่อหน้าเพจ (Page Name):** `sociallandingpage`

*(หมายเหตุ: หากในอนาคตต้องการแยกสถิติว่าคนเข้าดูหน้า Facebook, IG, หรือ Twitter หน้าไหนมากกว่ากัน จะต้องทำการเปลี่ยนค่าตัวแปร `__th_page` ในแต่ละหน้าให้แตกต่างกัน เช่น `sociallandingpage_fb`)*

---

## 2. Google Analytics (UA & GA4)

ได้ทำการฝังโค้ดชุดเดียวกันไว้ในทุกไฟล์ เพื่อเก็บข้อมูลพฤติกรรมผู้ใช้งาน โดยระบบของ Google Analytics จะใช้ URL ในการแยกหน้าเว็บให้โดยอัตโนมัติ

**รหัสที่ติดตั้งไว้ (เหมือนกันทุกหน้า):**
- **Universal Analytics (UA):** `UA-1565140-2`
- **Google Analytics 4 (GA4):** `G-DZ45Q72J1X`

**โค้ดที่ใช้งาน:**
```html
<!-- Global site tag (gtag.js) - Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-DZ45Q72J1X"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag() { dataLayer.push(arguments); }
  gtag('js', new Date());

  gtag('config', 'G-DZ45Q72J1X');
</script>

<script>
  (function (i, s, o, g, r, a, m) {
    i['GoogleAnalyticsObject'] = r; i[r] = i[r] || function () { (i[r].q = i[r].q || []).push(arguments) }, i[r].l = 1 * new Date(); a = s.createElement(o),
      m = s.getElementsByTagName(o)[0]; a.async = 1; a.src = g; m.parentNode.insertBefore(a, m)
  })(window, document, 'script', '//www.google-analytics.com/analytics.js', 'ga');

  ga('create', 'UA-1565140-2', 'auto');
  ga('send', 'pageview');
</script>
```

การทำงานทั้งหมดนี้ถูกติดตั้งไว้สมบูรณ์แล้วในทุกไฟล์ HTML ของโปรเจกต์นี้
