OBE Mapping Tool (CO–PO Mapping)

The OBE Mapping Tool is a lightweight, browser-based web application designed to help educators create, manage, and visualize Course Outcome (CO) – Program Outcome (PO) mappings as per Outcome-Based Education (OBE) practices followed by NBA and NAAC.

This tool runs entirely on the front end using HTML, CSS, and JavaScript, with no backend or database required. All data is stored securely in the browser using LocalStorage and can be exported for documentation and accreditation purposes.

✨ Key Features

✅ Add, edit, and delete Course Outcomes (COs) and Program Outcomes (POs)

🔢 Create a CO × PO mapping matrix with configurable mapping levels
(0 – No relation, 1 – Low, 2 – Medium, 3 – High)

📊 Automatic calculation of:

CO–PO Matrix

CO Attainment Percentage

PO contribution totals

📈 Interactive visualizations using Chart.js

CO Attainment (Bar Chart)

PO Distribution (Pie Chart)

💾 Auto-save data using LocalStorage

📤 Export data in multiple formats:

Excel (.xlsx)

CSV

JSON

📥 Import previously saved JSON files

🧪 Built-in sample data loader for quick demonstration

⚙️ Adjustable maximum mapping value (2 or 3)

🧮 Attainment Formula Used

For each Course Outcome (CO):

CO Attainment (%) =
100 × (Sum of CO–PO mapping values)
-----------------------------------
(Max Mapping Value × Number of POs)


This formula can be easily customized in the source code if required by institutional policies.

🛠 Technologies Used

HTML5 – Structure

CSS3 – Responsive UI design

JavaScript (Vanilla) – Application logic

Chart.js – Data visualization

SheetJS (xlsx) – Excel export

📂 Data Storage

All data is stored locally in the browser using LocalStorage

No internet connection or server is required after loading the page

Users have full control over exporting and clearing data

🎓 Use Cases

CO–PO mapping documentation for NBA / NAAC accreditation

Academic audits and internal quality assurance

Faculty course file preparation

Outcome attainment analysis and reporting

🚀 How to Use

Open index.html in any modern web browser

Add COs and POs

Define mapping strengths

View matrix and charts

Export results for documentation
