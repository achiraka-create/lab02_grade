
# Lab L2 · answers.md (TH)

ชื่อ-สกุล: Achira Kansuwan
รหัสนักศึกษา: 67111823
ลิงก์ repo: https://github.com/achiraka-create/lab02_grade

## Q1 · ลำดับเงื่อนไข
ทำไม if ใน `gradeFor()` ต้องเรียงจาก A ลงมา? ถ้าย้าย `if (score >= 50) return 'D';` ขึ้นเป็นบรรทัดแรก `gradeFor(85)` จะได้อะไร? และทำไมคะแนน 101 ต้อง throw แทนการคืน F?

ตอบ: เพราะต้องตรวจจากคะแนนสูงไปต่ำเพื่อให้ได้เกรดที่ถูก ถ้าตรวจคะแนนตั้งแต่ 50ก่อน คะแนน85จะได้ D แทน A ส่วนคะแนน 101 ต้องแจ้งข้อ error เพราะอยู่นอกช่วงคะแนน 0–100


## Q2 · null safety
ทำไม `nickname` เป็น `String?` แต่ `name` เป็น `String`? `nickname ?? name` ให้ค่าอะไรกับนักศึกษาแต่ละคนในแอปของคุณ?

ตอบ: เพราะนักศึกษาอาจไม่มีชื่อเล่น แต่ทุกคนต้องมีชื่อจริง คำสั่ง `nickname ?? name` จะแสดงชื่อเล่นก่อน ถ้าไม่มีจะแสดงชื่อจริง

- คนที่ 1: Nok Srisuk
- คนที่ 2: Chai
- คนที่ 3: Supitcha Wongsawat-Rattanaporn Na Ayutthaya


## Q3 · Layout
ตอนลบ `Expanded` รอบชื่อ คุณเห็นอะไร (คัดลอกข้อความ error) และเพราะอะไร? `LayoutBuilder` ใช้ค่าอะไรเลือก Row หรือ Column และทำไมดีกว่ากำหนดความกว้างตายตัว?

ตอบ: เจอแถบสีเหลืองสลับดำกับข้อความ
`RIGHT OVERFLOWED BY 25 PIXELS`
เพราะชื่อยาวเกินพื้นที่แสดงผล

LayoutBuilder ใช้ค่าbox.maxWidth ถ้ามากกว่า 600 จะใช้ Row ถ้าไม่เกิน 600 จะใช้ Column ทำให้ปรับแสดงผลตามขนาดหน้าจอได้



## ตารางทดสอบ

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
|---|---|---|---|
| Normal | score ของ Nok = 85 (ค่าเดิม) | วงกลมแสดง A | A |
| Boundary | แก้เป็น 80 แล้วกด r | A | A |
| Boundary | แก้เป็น 79.9 แล้วกด r | B+ | B+ |
| Boundary | แก้เป็น 49.9 แล้วกด r | F | F |
| Failure | แก้เป็น 101 แล้วกด r | จอแดง RangeError (แล้วแก้กลับเป็น 85) | จอแดง RangeError และแก้กลับเป็น 85 แล้ว |
| Layout | หมุนจอเป็นแนวนอน | การ์ด 3 ใบในแถวเดียว ชื่อยาวขึ้นบรรทัดใหม่ ไม่มีแถบเหลืองดำ | ตรงตามที่คาดหวัง |
| Automated | `flutter test` | “All tests passed!” | ผ่านทั้ง 12 รายการบน GitHub Actions |


## การใช้ AI
(ใช้ AI ไหม ตัวไหน ใช้ทำอะไร · ไม่ใช้ เขียนว่า “ไม่ใช้”)

ตอบ: ใช้ ChatGPT ช่วยอธิบายโค้ด แนะนำขั้นตอนการทำงาน และแก้error

---

# Lab L2 · answers.md (EN)

Name: Achira Kansuwan
Student ID: 67111823
Repo link: https://github.com/achiraka-create/lab02_grade

## Q1 · Order of checks
Why must the ifs in `gradeFor()` go from A down? If `if (score >= 50) return 'D';` were the first check, what would `gradeFor(85)` return? And why does 101 throw instead of returning F?

Answer: Checking from high to low gives the correct grade. If D is checked first, 85 returns D instead of A. A score of 101 throws an error because it is outside the valid range of 0–100.


## Q2 · null safety
Why is `nickname` a `String?` but `name` a `String`? What does `nickname ?? name` give for each student in your app?

Answer: A nickname is optional, but a name is required. The expression `nickname ?? name` returns the nickname if available, otherwise the name.

- Student 1: Nok Srisuk
- Student 2: Chai
- Student 3: Supitcha Wongsawat-Rattanaporn Na Ayutthaya


## Q3 · Layout
When you removed the `Expanded` around the name, what did you see (copy the error text), and why? What value does `LayoutBuilder` use to pick Row or Column, and why is that better than a fixed width?

Answer: I saw yellow and black stripes with the message
`RIGHT OVERFLOWED BY 25 PIXELS`
because the name was too long for the available space.

`LayoutBuilder` uses `box.maxWidth`. If the width is greater than 600, it uses Row. Otherwise, it uses Column. This allows the layout to adapt to different screen sizes.



## Test table

| Type | Input or action | Expected | Actual |
|---|---|---|---|
| Normal | Nok’s score = 85 (as given) | the circle shows A | A |
| Boundary | change it to 80, press r | A | A |
| Boundary | change it to 79.9, press r | B+ | B+ |
| Boundary | change it to 49.9, press r | F | F |
| Failure | change it to 101, press r | red screen, RangeError (then set it back to 85) | Red screen, RangeError, restored to 85 |
| Layout | rotate to landscape | 3 cards in one row, the long name wraps, no stripes | As expected |
| Automated | `flutter test` | “All tests passed!” | 12 tests passed on GitHub Actions |


## AI use
(Did you use AI? Which tool, and for what? If not, write “none”.)

Answer: I used ChatGPT to explain the code, guide me through the lab, and fix errors.
