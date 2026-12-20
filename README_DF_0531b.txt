DRAGON FRONTLINE v0.5.31b | แก้จอยเดิน TPS และ FPV
แตก ZIP แล้วอัปโหลด medieval-0531b.html และ df-engine-0531b.html พร้อมกันใน main ตำแหน่งเดียวกับรุ่นก่อน
https://github.com/paiboonwaritsara-ops/Dragon-Frontline
Commit
v0.5.31b Reset walking joystick on touch release and interrupted gestures
สนามทดลอง https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-0531b.html?v=0.5.31b&test=1
เกมปกติ https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-0531b.html?v=0.5.31b

เลือกคู่ เริ่มทดลอง แล้วกด เดินบนกำแพง
1. ดันจอยเฉียงแล้วปล่อย ตรวจว่าปุ่มกลับกลางและตัวละครหยุด
2. ลากนิ้วออกนอกวงแล้วปล่อย ลองลากซ้ำทันที
3. เดินพร้อมหมุนกล้อง ปล่อยนิ้วเดินก่อน และทดลองสลับลำดับ
4. ขณะเดินลองสลับแอปแล้วกลับเข้าเกม ตรวจว่าจอยไม่ค้าง
5. ลองทั้ง TPS และ FPV บนพื้นและกำแพง ขอบกำแพงยังกันตก ให้ดันตามแนวกำแพง
6. กดลงบันไดแล้วดันจอยเพื่อยกเลิกการเดินลงอัตโนมัติ จากนั้นปล่อยจอยเพื่อหยุด
แก้เฉพาะจอยเดินของผู้ขี่ ทดสอบเหตุการณ์จำลองด้วย Node ยังต้องตรวจจอสัมผัส iPad จริง
