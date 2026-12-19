DRAGON FRONTLINE v0.5.12a | Automatic carts
Base v0.5.12. Upload both HTML files together to main at repository root.
https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-0512a.html?v=0.5.12a
Commit: v0.5.12a - Restore automatic hauling and add permanent cart handlers

คนจูงเป็นส่วนหนึ่งของเกวียนขนส่งและเกวียนค้า ไม่ใช้ประชากร ไม่ต้องเลือกคน ไม่แยกสั่งงาน
ระบบขนส่งเลือกคลังที่มีของและกลับฐานอัตโนมัติ การสร้างเที่ยวค้ายังใช้เงื่อนไขเดิม
โหลดเซฟเก่าจะล้างการผูกคนกับเกวียนและพยายามคืนงานเดิม
ตรวจรับโดยให้ทุกคนทำงาน สังเกตเกวียนรับส่งสองเที่ยว ดูตอนเลี้ยวและหยุดทั้ง 2D/3D จากนั้นลองส่งเกวียนค้าและโหลดเซฟเก่า
QA: Node syntax, isolated movement and delivery on clear paths, crew geometry and simulated legacy worker release passed. Browser, actual saves, obstacles and device rendering unverified.
