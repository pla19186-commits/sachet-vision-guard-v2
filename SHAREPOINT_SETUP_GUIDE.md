# คู่มือเชื่อมต่อข้อมูลส่วนกลางเข้า SharePoint (ไม่ต้องใช้ Power Apps)

## 1. สร้าง SharePoint List ชื่อ `Sachet_QC_Records`
สร้างคอลัมน์ (Text/Number) ให้ตรงตามนี้:
- `Inspection_ID` (Single line of text)
- `DateTime_TH` (Single line of text)
- `Machine` (Single line of text)
- `Product` (Single line of text)
- `Lot` (Single line of text)
- `SubLot` (Single line of text)
- `Lane` (Number)
- `AI_Status` (Single line of text)
- `Severity` (Single line of text)
- `Defect` (Single line of text)
- `Location` (Single line of text)
- `QC_Verification` (Single line of text)
- `QC_Corrected_Status` (Single line of text)
- `QC_Remark` (Single line of text)
- `Operator` (Single line of text)

## 2. สร้าง Power Automate Flow 2 ตัว (เชื่อมเว็บแอพเดิมเข้า SharePoint โดยตรง)
1. **Flow 1: SharePoint Save URL (POST)**
   - Trigger: `When an HTTP request is received` (Method: POST)
   - Action: `Apply to each` (`triggerBody()?['records']`) -> `Create item` (หรือ `Update item` เมื่อ `action == 'update_qc'`) ลงใน `Sachet_QC_Records`
   - นำ HTTP POST URL มาวางในช่อง **SharePoint Save URL** ในปุ่มตั้งค่า (`⚙️`) ของเว็บแอพ
2. **Flow 2: SharePoint Read URL (GET)**
   - Trigger: `When an HTTP request is received` (Method: GET)
   - Action: `Get items` จาก `Sachet_QC_Records` (Top Count: 200, Order By: `ID desc`) -> `Response` (Status 200, Body: `outputs('Get_items')?['body/value']`)
   - นำ HTTP GET URL มาวางในช่อง **SharePoint Read URL** ในปุ่มตั้งค่า (`⚙️`) ของเว็บแอพ

## 3. เชื่อม Power BI / Teams (ไม่บังคับ)
เชื่อมต่อ Power BI Desktop เข้ากับ SharePoint List `Sachet_QC_Records` เพื่อให้ผู้บริหารดู Dashboard ร่วมกันแบบ Real-time ได้ทันที
