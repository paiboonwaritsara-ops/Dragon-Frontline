DRAGON FRONTLINE v0.5.17 | Ground TPS / FPV and one-second selection notices
Base v0.5.16. Upload medieval-0517.html and df-engine-0517.html together to main root.
https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-0517.html?v=0.5.17
Commit: v0.5.17 - Add on-foot rider TPS and FPV controls and hide selection notices after one second

2D และ 3D ข้อความเลือกตัวละครกับสั่งเดินหายหลัง 1 วินาที เลือกตัวเดิมต่อได้โดยดูวงทอง กดเลิกเลือกใน 2D หรือ × ใน 3D
Kingdom + Lore > สนาม 3D > เรียกผู้ขี่ฝ่ายเราออกมา > แตะตัวหรือป้ายมังกร > TPS หรือ FPV
ใช้จอยซ้ายเดิน ลากบนสนามเพื่อหันมุมมอง ปล่อยเพื่อหยุด กดกลับเมืองเพื่อคืนกล้อง RTS โดยผู้ขี่ยังอยู่ที่เดิม
เข้าโหมดเดินเองจะหยุดคำสั่งเดินเดิม ชาวบ้านที่มีพันธะต้องว่างและไม่ขนสินค้า และอาจต้องมอบงานใหม่หลังควบคุม
ทดสอบข้อความซ้ำ จอยสองนิ้ว เปลี่ยนมุมกล้อง ยืนยันออกเขต และกลับไปสั่งเดินแบบแตะ
ระบบขึ้นอานด้วยการเดินไปหามังกรอยู่ในแผนต่อไป
QA: Node syntax, simulated timers for both pages, camera vectors and reset, walking, boundaries, movement, rider registry, summons, carts and trade. No real Safari, WebGL or device tests. TPS camera may clip through nearby scenery.
