# Inventory-forecasting-with-simple-linear-regression-using-C
This is my first ever C project. I'm grateful for my friend for advising me to make a different way to generate output and give me unique and complex thoughts. I tried my best. I may have used AI for debugging but strict with my logic till its correct.

## Output Demonstration

### Input-Output Process
<p align="center">
  <img src="output_demonstration/input_process.png" width="50%">
  <img src="output_demonstration/output_process.png" width="40%">
</p>

### Output Format
<p align="center">
  <img src="output_demonstration/report/report-1.png" width="25%">
  <img src="output_demonstration/report/report-2.png" width="25%">
  <img src="output_demonstration/report/report-3.png" width="25%">
  <img src="output_demonstration/report/report-4.png" width="25%">
  <img src="output_demonstration/report/report-5.png" width="25%">
</p>

## Project Features

- Sales and stock data reading through file handling.
- Data organization by product category.
- Ascending order sorting.
- Quartile analysis (Q1, Q2, Q3).
- Interquartile Range (IQR) and fence calculation.
- Quartile-based dataset filtering.
- Arithmetic mean and trimmed mean.
- Standard deviation and skewness analysis.
- Simple Linear Regression.
- Regression graph generation using GNUplot.
- Automated PDF report generation using LaTeX.

## Technologies Used

- C Programming
- GCC Compiler
- GNUplot
- LaTeX (pdflatex)

## Project Files

| File | Description |
|---|---|
| `project1.c` | Main C source code |
| `saleshistory.txt` | Historical sales dataset |
| `stockhistory.txt` | Stock/preparation dataset |

## How to Run

Compile:

```bash
gcc project1.c -o project1.exe -lm
```

Run:

```bash
project1.exe
```

Requirements:
- Windows
- GCC
- GNUplot
- LaTeX with pdflatex
