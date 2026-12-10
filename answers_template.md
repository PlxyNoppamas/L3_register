# Lab L3 · answers.md (TH)

ชื่อ-สกุล: นางสาวนพมาศ ปานเพชร
รหัสนักศึกษา: 67113084
ลิงก์ repo: https://github.com/PlxyNoppamas/L3_register.git

## Q1 · Requirement → โค้ด
- **AC ที่เลือก:** AC3 — เมื่อกรอก Student ID เป็น `"66a2345"` หรือ `"661234"` แล้วกด Register ต้องแสดง `"Digits only"` หรือ `"Must be 7-10 digits"`
- **บรรทัดโค้ดใน `lib/validators.dart` (`validateStudentId`):**
  - ตรวจว่ามีตัวอักษรที่ไม่ใช่ตัวเลข: `if (!_digits.hasMatch(text)) return 'Digits only';`
  - ตรวจความยาวตัวเลข: `if (text.length < 7 || text.length > 10) return 'Must be 7-10 digits';`
- **Test ที่ตรวจ:** กลุ่มเทสต์ของ `validateStudentId` / AC3 ใน `validators_test.dart` และแถว AC3 ในตารางทดสอบด้านบน
- **ถ้าเปลี่ยน requirement เป็น “รหัส 8 หลักพอดี”:** แก้ใน `validateStudentId` ตรงเงื่อนไขความยาวจาก `text.length < 7 || text.length > 10` เป็น `text.length != 8` พร้อมแก้ข้อความ error และอัปเดต test รวมถึงตาราง AC ให้ตรงกัน

## Q2 · Event flow
- **ลำดับการทำงานตั้งแต่กด Register จนเห็น SnackBar:**
  1. ผู้ใช้กดปุ่ม `Register` ทำให้เรียกฟังก์ชัน `_register()`
  2. เรียก `_formKey.currentState!.validate()` เพื่อรัน validator ทั้ง 4 ช่อง หากมีช่องใดไม่ผ่านจะ `return` หยุดทำงานทันที
  3. เมื่อผ่านทั้งหมด จะดึงค่าจาก `_name.text.trim()` และ `_id.text.trim()`
  4. เรียก `setState(() => _count++)` เพื่อเพิ่มค่าตัวนับและสั่งให้ Flutter เรียก `build()` วาด UI ใหม่ (อัปเดตข้อความ `Registered: $_count`)
  5. เรียก `ScaffoldMessenger.of(context).showSnackBar(...)` เพื่อแสดง `SnackBar` แจ้งผล
  6. วนลูปเรียก `c.clear()` เพื่อล้างข้อความใน `TextEditingController` ทั้ง 4 ช่อง
- **ทำไม `_count++` ต้องอยู่ใน `setState` แต่ SnackBar ไม่ต้อง:** `_count` เป็นตัวแปร state ที่นำไปแสดงผลบน widget tree การเปลี่ยนค่าใน `setState` จะแจ้งให้ framework รู้ว่า state เปลี่ยนและต้องเรียก `build()` เพื่ออัปเดตตัวเลขบนหน้าจอ ส่วน `SnackBar` ถูกส่งไปแสดงผ่าน `ScaffoldMessenger` ซึ่งจัดการแสดงผลแถบแจ้งเตือนของตัวเองโดยตรง ไม่ได้อาศัยการ `setState` ของ widget หน้าฟอร์ม

## Q3 · ลำดับการตรวจและค่าขอบ
- **ทำไม `validateStudentId` ตรวจ ว่าง → ตัวเลข → ความยาว:** ถ้าช่องว่างควรแจ้ง `'Required'` ก่อน หากมีตัวอักษรปนอยู่ไม่ควรฟ้องเรื่องจำนวนหลักให้สับสน จึงตรวจว่าเป็นตัวเลขล้วน (`_digits.hasMatch(text)`) ก่อน แล้วค่อยตรวจความยาว (`7-10` หลัก) เมื่อมั่นใจว่าทุกตัวเป็นตัวเลขแล้ว
- **ค่าขอบที่เลือกและเหตุผล:**
  - **Year (ช่วง 1–8):** เลือก `0` (อยู่นอกขอบล่าง `< 1`) และ `8` (อยู่บนขอบบนสุดที่ยังถูกต้อง) เพื่อทดสอบว่าค่าต่ำกว่าขอบล่างถูกปฏิเสธและค่าบนสุดยังผ่าน
  - **Student ID (ความยาว 7–10 หลัก):** เลือกความยาว `6` หลัก เช่น `"661234"` (ต่ำกว่าขอบล่าง `7` หลัก) และ `10` หลัก (ขอบบนสุดที่ยังถูกต้อง) เพื่อตรวจจุดเปลี่ยนระหว่างไม่ผ่านเกณฑ์กับผ่านเกณฑ์


## ตารางทดสอบ

## ตารางทดสอบ AC1–AC6

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
| :--- | :--- | :--- | :--- |
| AC1 | ทุกช่องว่าง กด Register | “Required” 4 ช่อง ไม่มี SnackBar | ขึ้น “Required” ทั้ง 4 ช่อง ไม่มี SnackBar และตัวนับยังเป็น 0 |
| AC2 | Name “ Nok” ช่องอื่นถูก | SnackBar "Registered: Nok (6612345)" | แสดง SnackBar "Registered: Nok (6612345)" และตัดช่องว่างหน้าชื่อออก |
| AC3 | Student ID "66a2345" | "Digits only" | แสดงข้อความ "Digits only" ใต้ช่อง Student ID |
| AC3 | Student ID "661234" (6 หลัก) | "Must be 7-10 digits" | แสดงข้อความ "Must be 7-10 digits" ใต้ช่อง Student ID |
| AC4 | Email "nok@mail" | "Invalid email" | แสดงข้อความ "Invalid email" ใต้ช่อง Email |
| AC5 | Year 0 แล้ว 9 | “Must be 1-8” ทั้งสองค่า | ขึ้น “Must be 1-8” ทั้งตอนกรอก 0 และตอนกรอก 9 |
| AC5 | Year 1 แล้ว 8 | ผ่าน ไม่มี error | ผ่านทั้งสองค่า ไม่มี error ใต้ช่อง Year |
| AC6 | กรอกถูกทุกช่อง กด Register | SnackBar ช่องว่างหมด “Registered: 1" | แสดง SnackBar ช่องกรอกถูกล้างหมด และตัวนับเป็น “Registered: 1" |

## การใช้ AI
(ใช้ AI ไหม ตัวไหน ใช้ทำอะไร · ไม่ใช้ เขียนว่า “ไม่ใช้”)
ใช้ AI ใช้ Gimini ใช้เป็นตัวช่วยแนะนำแนวทางและแก้ error บางอัน
---

# Lab L3 · answers.md (EN)

Name: 
Student ID: 
Repo link: 

## Q1 · Requirement → code
Pick one of AC3–AC5. Point at the line in `validators.dart` that satisfies it, and say which test (test name or table row) checks it. If the requirement became “exactly 8 digits”, what would you change?


## Q2 · Event flow
Trace what runs, in order, from tapping Register to seeing the SnackBar. Why must `_count++` be inside `setState`, while showing the SnackBar does not need it?


## Q3 · Order of checks and boundaries
Why does `validateStudentId` check empty → digits → length in this order? Name 2 boundary values for Year and 2 for Student ID that you tested, and say why you chose them.


## Test table

| Type | Input or action | Expected | Actual |
|---|---|---|---|
| AC1 | all fields empty, tap Register | “Required” ×4, no SnackBar |  |
| AC2 | Name “  Nok  ”, the rest valid | SnackBar “Registered: Nok (6612345)” |  |
| AC3 | Student ID “66a2345” | “Digits only” |  |
| AC3 | Student ID “661234” (6 digits) | “Must be 7–10 digits” |  |
| AC4 | Email “nok@mail” | “Invalid email” |  |
| AC5 | Year 0, then 9 | “Must be 1–8” for both |  |
| AC5 | Year 1, then 8 | accepted, no error |  |
| AC6 | all fields valid, tap Register | SnackBar, fields empty, “Registered: 1” |  |

## AI use
(Did you use AI? Which tool, and for what? If not, write “none”.)
