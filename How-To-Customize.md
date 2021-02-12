* ให้เพิ่มได้ทุกวิดีโอ ไม่จำเป็นต้องเป็นเพลง
  * ตั้งแต่ 1.4.0 ขึ้นไป
    
    ตั้งค่าในไฟล์ config.php ตั้งให้ $onlymusic เป็น "off"

  * เวอร์ชั่นต่ำกว่า 1.4.0
    
    ให้ลบ `if ($test["items"][0]["snippet"]["categoryId"] != '10'){` กับเพื่อนออกในหน้า amq.php
    และให้ลบ `&videoCategoryId=10` ออกในหน้า addmusic.html