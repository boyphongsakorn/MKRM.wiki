* ให้เพิ่มได้ทุกวิดีโอ ไม่จำเป็นต้องเป็นเพลง
  * ตั้งแต่ 1.4.0 ขึ้นไป
    
    ตั้งค่าในไฟล์ config.php ตั้งให้ $onlymusic เป็น "off"

  * เวอร์ชั่นต่ำกว่า 1.4.0
    
    ให้ลบ `if ($test["items"][0]["snippet"]["categoryId"] != '10'){` กับเพื่อนออกในไฟล์ amq.php
    และให้ลบ `&videoCategoryId=10` ออกในไฟล์ addmusic.html
* แสดง QR Code
  * ตั้งแต่ 1.4.0 ขึ้นไป
    
    ใส่ไว้ให้ตั้งแต่เริ่มต้นแล้วแต่สามารถตั้งค่าในไฟล์ config.php ได้เพื่อปิด QR Code โดยตั้งให้ $qrcode เป็น "off"

  * เวอร์ชั่นต่ำกว่า 1.4.0
    
    ใส่ `<img id="qrcode" alt="Avatar" style="position:fixed;right:0;bottom:0;width: 200px;">` ใน body ของไฟล์ index.html
    
    ใส่ `document.getElementById("qrcode").src = "http://api.qrserver.com/v1/create-qr-code/?data=" + encodeURI("https://"+ window.location.hostname + "/addmusic.html") + "&size=100x100"` ใน script ของไฟล์ index.html