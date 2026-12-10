# Inventory-forecasting-with-simple-linear-regression-using-C
This is my first ever C project. I'm grateful for my friend to advice me like make a unique way to generate and give me unique and complex thoughts. I tried my best and uses AI for debugging but strict with my logic till its correct.

# Inventory Forecasting with Simple Linear Regression Using C

## About the Project

This is my first-ever C programming project, developed as part of my journey into programming and Data Science.

The project focuses on inventory forecasting through statistical analysis of historical sales and stock/preparation records. It combines statistical techniques with Simple Linear Regression to explore sales patterns and generate forecasting insights.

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

