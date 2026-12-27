# Krunid Drive File Copier Studio — KDFCS V1.1.0
ระบบคัดลอกและสำรอง Google Drive • ครูนิดสตูดิโอ

Source code ฉบับเต็ม — Google Apps Script 5 ไฟล์หลัก และ Google Sheets 5 ชีตเท่าที่จำเป็น

## ไฟล์ในชุด
- code.gs: Backend, Drive API v3, สแกน, คัดลอก, คิว, Checkpoint, Retry, ตารางเวลา และ API
- Setup.gs: Schema 5 ชีต, ติดตั้งเริ่มต้น และ Worker Trigger
- index.html: Layout
- style.html: Responsive CSS, Light/Dark, Sidebar, Toast
- javascript.html: หน้าใช้งาน, การเชื่อม Backend, Demo Mode
- appsscript.json: Manifest เปิด Advanced Drive API v3 และกำหนด Scope
- github/index.html: Portal สำหรับ GitHub Pages (ใส่ URL /exec ของ Web App)
- github/demo.html: Demo HTML เปิดใน Browser ได้โดยไม่เชื่อม Google
- INSTALL_GUIDE.md, DATABASE_SCHEMA.md, USER_MANUAL.md, API_REFERENCE.md, CHANGELOG.md, TEST_RESULTS.md
- tests/: ทดสอบ Backend และ Frontend จำลอง รวมสคริปต์ Playwright

## ความสามารถ
- ต้นทางไฟล์หรือโฟลเดอร์ ตรวจ Google Drive ID / URL และสิทธิ์ปลายทาง
- My Drive และ Shared Drive ตามสิทธิ์และผลที่ API รายงาน; ระบุ Folder ID โดยตรงได้
- สแกนหลายระดับแบบแบ่งหน้า เก็บโครงสร้างและ Checkpoint, เพิ่ม Scan Limit
- สรุปไฟล์ โฟลเดอร์ ขนาดที่ทราบ ทางลัด และรายการจำกัดสิทธิ์
- เลือกไฟล์/โฟลเดอร์ ค้นหา กรองประเภท ช่วงวันที่แก้ไข และนามสกุล
- คัดลอก Batch, คิว, Pause/Resume/Cancel, Retry, ทำซ้ำ
- ตรวจชื่อซ้ำ: เปลี่ยนชื่อ, ข้าม, ใช้โฟลเดอร์เดิม
- สำรองเฉพาะที่เปลี่ยน (source ID + modifiedTime ของสำเนาที่เครื่องมือนี้สร้าง), ตั้งเวลา และแม่แบบ
- ประวัติ, Log, CSV/JSON รายงาน, พิมพ์ A4, ตรวจสอบสำเนา 20 รายการต่อคำสั่ง
- ตั้งค่าธีม, Batch, ขอบเขต และแจ้งเตือนอีเมลบัญชีเจ้าของ
- Portal GitHub Pages และ Demo Mode ไม่ใช้ข้อมูลจริง

## ขอบเขต / ข้อควรทราบ
รุ่นนี้ใช้บัญชีเจ้าของเพียงบัญชีเดียวต่อการติดตั้ง เพื่อป้องกันผู้ใช้คนอื่นสั่ง Worker ที่ทำงานภายใต้สิทธิ์เจ้าของ. ไม่เปิดแชร์ Anyone และไม่เปลี่ยนสิทธิ์ต้นฉบับ ไม่ลบหรือเขียนทับไฟล์เดิม. การคัดลอกอาจสืบทอดการแชร์ของโฟลเดอร์ปลายทาง ควรตรวจสอบก่อนเริ่ม.

หน้าจอใหม่โทน Midnight Teal. คุณสมบัติเดิมจัดกลุ่มในเมนูเดียวกัน ไม่ได้แยก 30 หน้า. รุ่นนี้ยังไม่มี Google Picker SDK, OAuth หลายผู้ใช้, ระบบบทบาทแยก, อัปโหลดโลโก้, ภาษาอังกฤษทั้งระบบ, ETA, Priority Queue กำหนดเอง หรือกราฟรายเดือนเต็มรูปแบบ. ตรวจความสมบูรณ์ด้วย metadata/MD5 เมื่อ API มีข้อมูล ไม่รับรองความเหมือนเนื้อหา Google Workspace.

- Worker ประมาณทุก 5 นาที ไม่รับประกันเวลาที่แน่นอน.
- สแกนสูงสุดที่ซอฟต์แวร์กำหนด 100,000 รายการต่อ Job; ประสิทธิภาพขึ้นกับ Drive API, Apps Script, Sheets และขนาดฐานข้อมูล ไม่รับประกันว่าจะสำเร็จที่เพดาน.
- Checkpoint + appProperties ช่วยป้องกันสำเนาซ้ำ; eventual consistency/ข้อผิดพลาดที่ไม่แน่นอนอาจทำให้สำเนาซ้ำในบางเหตุการณ์ จึงต้องตรวจผล.
- Shortcut ที่ไม่เลือกสร้างทางลัดใหม่จะถูกข้าม; ไม่ตาม Shortcut ไปคัดลอกเป้าหมาย.
- incremental ใช้สำเนาเดิมที่มี appProperties ที่ระบบสร้างเท่านั้น; ไม่ตรวจความเหมือนของเนื้อหาปลายทางหากถูกแก้ไขภายหลัง. เมื่อใช้ incremental จะปิดการต่อท้ายวันที่.
- PARTIAL รวมรายการข้ามที่ตั้งใจไม่เลือก.
- ยังไม่ได้ Deploy หรือทดสอบ Google Drive จริงในบัญชีผู้ใช้ ทดสอบบริการจำลองและไวยากรณ์ตาม TEST_RESULTS.md.
- Demo อยู่ในหน่วยความจำ รีเฟรชแล้วกลับเป็นข้อมูลตัวอย่าง.

อ่าน INSTALL_GUIDE.md ก่อนติดตั้งจริง.
