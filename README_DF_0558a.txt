DRAGON FRONTLINE v0.5.58a | แก้กล้องขึ้นขี่แล้วเด้งกลับ 2D
แตกไฟล์แล้วอัปโหลด medieval-0558a.html และ df-engine-0558a.html พร้อมกันที่ราก main
https://github.com/paiboonwaritsara-ops/Dragon-Frontline
Commit
v0.5.58a Fix 3D fallback on mounting by restoring TPV and FPV camera access to the renderer
สนามทดลอง https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-0558a.html?v=0.5.58a&test=1
เกมปกติ https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-0558a.html?v=0.5.58a

เปิดลิงก์ใหม่ เช็กเลข 0.5.58a แล้วกดเดินขึ้นขี่
1. ขึ้นขี่แล้วอยู่ใน 3D อย่างน้อย 10 วินาที
2. สลับ TPV / FPV แล้วบิน เร่ง เลี้ยวและมองรอบตัว
3. ลงจอด ลงเดิน ขึ้นขี่ซ้ำรวม 3 รอบ
4. กลับ RTS แล้วลองสลับบัญชาการ AI และสนาม 3D ซ้ำ
5. ตรวจรายการกล้อง v0.5.58 ต่อเมื่อไม่เด้งแล้ว
แก้การเข้าถึง lens555 และ dragonRoot ของกล้อง โดยคงระบบกู้คืน 3D เดิม
ทดสอบจำลองใน Node แล้ว รอตรวจบน iPad จริง
