# Levey-Jennings QC Analyzer

A browser-based **Internal Quality Control (IQC)** charting and statistical analysis tool built for clinical laboratories (Biochemistry, Hematology, Immunology, Serology, and Microbiology). All calculations run 100% locally in your browser—no QC data is uploaded to any server.

🔗 **Live App:** [Launch Levey-Jennings QC Analyzer](https://i-am-masud-molla.github.io/lj-qc-analyzer/)

---

## Key Features

* **Multi-Level QC Support:** Configure 1 to 10 control levels (High, Low, Positive, Negative) with custom units and run counts.
* **Flexible Data Entry:** Enter values directly in the web table (with dynamic **+ Add Row** / delete controls) or upload/download **CSV / Excel (`.xlsx`)** templates.
* **Statistical Engine:** Automatically computes Arithmetic Mean ($\bar{x}$), Sample Standard Deviation ($s$, using Bessel's correction $N - 1$), Inter-Run CV%, Cumulative Run CV%, and signed Z-Scores ($Z$).
* **Westgard Multi-Rule Evaluation:** Evaluates six decision rules ($1_{2s}$, $1_{3s}$, $2_{2s}$, $R_{4s}$, $4_{1s}$, $10_x$) with color-coded chart markers and violation alerts.
* **CLSI C24 Controls:**
  * **Exclude Failed Runs:** Omit confirmed out-of-control runs from Mean, SD, and CV% calculations while displaying them as hollow red markers on the chart.
  * **Lot Change Dividers:** Mark reagent or control lot changes with labeled vertical dashed lines.
  * **Combined Multi-Control Z-Score Chart:** Optional unified chart plotting all control levels on a single $-3$ to $+3\text{ SD}$ axis.
* **4 Print / PDF Export Modes:**
  1. Standard IQC Report (Portrait, without CV%)
  2. Standalone L-J Charts Only (Landscape, 1 QC per page)
  3. Full IQC Report with Overall CV%
  4. Comprehensive IQC Report with Cumulative Run CV%
* **Rich Excel Export (`.xlsx`):** Downloads a formatted 3-sheet workbook (`Summary_Stats`, `Analyzed_Run_Log`, and `LJ_Charts` with embedded high-resolution graphs).
* **Built-In IQC Reference Guide:** Tap the **`?`** button in the header for quick formulas, Westgard rules, and CLSI C24 guidelines.

---

## How to Use

1. **Step 1 — Configure:** Enter your laboratory name, analyte/parameter, kit/lot details, and number of control levels, then click **Confirm Configuration**.
2. **Step 2 — Enter Data:** Choose **Direct Web Table Entry** or **Download / Upload Spreadsheet**, select your control limit basis (Calculated, Lab-established, or Manufacturer-assigned), and optionally mark **Exclude** or **New Lot** runs.
3. **Step 3 — Analyze & Export:** Click **Calculate Statistics & Plot Charts** to generate your L-J charts, then use **Export Excel (.xlsx)** or **Print / Export PDF** to save your report.

---

## Data Privacy

This application runs entirely client-side in your web browser. No laboratory or quality control data is transmitted to or stored on any external server.

---

## Built With

* HTML5, CSS3 (Tailwind CSS), and Vanilla JavaScript
* [Chart.js](https://www.chartjs.org/) — Interactive Levey-Jennings plotting
* [MathJax](https://www.mathjax.org/) — Mathematical formula typesetting
* [SheetJS](https://sheetjs.com/) & [ExcelJS](https://github.com/exceljs/exceljs) — Spreadsheet import and chart-embedded `.xlsx` export
