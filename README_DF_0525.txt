DRAGON FRONTLINE v0.5.25 | หน่วยดับไฟประจำเมือง

แตก ZIP ในแอปไฟล์บน iPad แล้วเข้า https://github.com/paiboonwaritsara-ops/Dragon-Frontline
เลือก main > Add file > Upload files เลือก medieval-0525.html และ df-engine-0525.html พร้อมกันที่ระดับเดียวกับไฟล์ 0524 เก็บไฟล์เดิมไว้
Commit changes
v0.5.25 Add material-based fire spread, village wells and automatic bucket crews

หลัง GitHub Pages อัปเดต
ทดลอง https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-0525.html?v=0.5.25&test=1
เล่นปกติ https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-0525.html?v=0.5.25

ตรวจรับ
1. ตรวจเลขรุ่น เลือกคู่ เปิดอาคารไว้แล้วเริ่มทดลอง มองหาบ่อน้ำใกล้ HQ เมื่อมีที่ว่าง
2. กด 🔥 ซ้อมดับไฟ ดูคนไปบ่อ ถือถัง ราดน้ำ และกลับทำงานเดิม การซ้อมไม่ลด HP
3. ปิด 💧 ดับไฟอัตโนมัติ แล้วซ้อมใหม่ในอากาศแห้ง ดูไฟลามไปอาคารฝ่ายเดียวกันที่อยู่ใกล้ ไม้ติดเร็วกว่าหินเมื่อระยะเท่ากัน
4. กด 💦 ดับไฟทางซ้ายขณะปิดอัตโนมัติ แล้วเปิดอัตโนมัติอีกครั้ง
5. ตรวจว่าเกวียนยังวิ่ง เลือกหน่วยได้ และสลับ RTS/TPS/FPV ได้

บ่อเติมน้ำได้ไม่จำกัด ส่งชาวบ้านที่ว่างหรือพักงานได้สูงสุด 2 คนต่อฝ่าย คนขนของ คนจูงเกวียน และผู้ขี่ไม่เข้าทีม
ยอดลามและราดน้ำรวมทุกฝ่ายในรอบ จำนวนคนที่ปุ่มเป็นของฝ่ายเรา ฝนลดการลาม
ทดสอบตรรกะด้วย Node และจำลองเอฟเฟกต์ ยังต้องตรวจภาพ WebGL และสัมผัสบน iPad จริง
