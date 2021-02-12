1. ดาวน์โหลดไฟล์จากหน้า [Releases](https://github.com/boyphongsakorn/MKRM/releases)
1. ให้ทำการแตกไฟล์
![Unzip](https://i.ibb.co/vwBHGTw/44.png)
1. ให้นำไฟล์นามสกุล PHP และ HTML ทั้งหมดเข้าไปยัง Server
1. สร้างฐานข้อมูลขึ้นมาแล้วนำไฟล์นามสกุล SQL Import เข้าไปยังฐานข้อมูลนั้น
1. ตั้งค่าฐานข้อมูลในไฟล์ config.php
1. ตั้งค่าในไฟล์ addmusic.html และ amq.php โดยเปลี่ยนจาก youtubedataapi เป็นคีย์ API จาก [Youtube Data API](https://developers.google.com/youtube/v3/getting-started) (ตั้งแต่เวอร์ชั่น 1.4.0 ขึ้นไป ให้เปลี่ยน YouTube Data API Key ในไฟล์ config.php อย่างเดียว)
1. ให้เครื่องที่ต้องการจะเปิดเพลงให้ลูกค้าให้เข้าไฟล์ index.html ผ่านเซิฟเวอร์ และให้ลูกค้าสแกนหรือเข้าหน้า addmusic.html (ตั้งแต่เวอร์ชั่น 1.4.0 มี QR Code ในหน้า index.html แล้วแต่สามารถปิดได้ในไฟล์ config.php โดยตั้ง qrcode เป็น "off") เพื่อเพิ่มเพลง เท่านี้ก็เสร็จเรียบร้อยแล้ว

# วิธีการติดตั้งแบบวิดีโอ

[![วิธีการติดตั้งแบบวิดีโอ](https://img.youtube.com/vi/1ZGIKMEDoKw/0.jpg)](https://www.youtube.com/watch?v=1ZGIKMEDoKw)