# TIDDOI V3.9.6 Static

อัปเดตจาก V3.9.4

- หน้า "จำลองขาย" เพิ่มกรอบสรุป 2 ช่องใต้ค่าเฉลี่ยเดิม/หุ้นที่มี
  - กำไร: คำนวณจาก (ราคาขาย - ค่าเฉลี่ยเดิม) × หุ้นที่มี
  - % กำไร: คำนวณจากกำไร ÷ ต้นทุนรวมเดิม × 100
- ช่อง "หุ้นที่มี" เปลี่ยนตัวเลขเป็นสีขาว
- ราคาขายคำนวณใหม่แบบ real-time เมื่อพิมพ์ตัวเลข


## V3.9.6
- Fix DCA input rows: default values remain 50, 100, 150, 200, 250, 300.
- User can edit each amount and the new average/share count/portfolio weight recalculates in real time.
