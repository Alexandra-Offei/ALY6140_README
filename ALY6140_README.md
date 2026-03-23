# ALY 6140 — Python and Analytics Systems Technology

**Northeastern University · Roux Institute**  
**Course:** ALY 6140 Python and Analytics Systems Technology  
**Language:** Python · pandas · NumPy · seaborn · matplotlib

---

## Overview

This course covered Python programming fundamentals through to applied data analytics and systems thinking. Assignments progressed from core Python syntax to NumPy array operations, pandas data wrangling, and data visualisation with real-world datasets.

---

## Projects

### Module 1 — Python Fundamentals
Core Python programming with a focus on clean, well-structured code:

- Function definition with return values and type hints
- Mathematical operations: square roots, min/max logic, unit conversion
- f-string formatting for structured string output
- `while` loops with conditional logic (printing every 3rd odd number)
- Functions: `min_square`, `sum_squares`, `personal_info`, `length_converter`

---

### Module 3 — NumPy & pandas: US Airport Traffic
**Dataset:** February 2011 US airport traffic · Plotly public dataset

**NumPy array operations (12×6 array):**
- Shape, dimensions, element type inspection
- Standard deviation calculation
- Position of maximum value (`np.unravel_index`)
- Zero-filled, one-filled, and square-root arrays
- Matrix multiplication with transpose (`np.dot`) → 12×12 result

**pandas DataFrame analysis:**
- Filtering rows with traffic > 10,000 (with thousands formatting)
- Column inspection and row selection by position
- State with 8th largest total airport traffic
- State with second-most airports
- City with least traffic among multi-airport cities
- Total traffic for all states bordering Massachusetts

---

### Module 4 — Data Wrangling & Visualisation: Walmart Store Openings ⭐
**Dataset:** 1962–2006 Walmart store openings · Plotly public dataset

- Date column parsing (`pd.to_datetime`) for OPENDATE and date_super
- Super store vs regular store filtering and aggregation
- State with 7th highest total super store count
- City with 5th highest total store count
- **Cumulative store opening function:** takes a state abbreviation, returns a sorted DataFrame of running store count over time
- **Time series plot:** Cumulative Walmart openings in Idaho (seaborn line plot)
- **Bar chart:** Total stores in states bordering Arkansas (seaborn bar plot)

---

### Template.py — Production-Style File I/O Module ⭐
A clean, well-documented Python module demonstrating software engineering discipline:

- `read_txt()` — text file reader with encoding handling
- `read_csv()` — pandas DataFrame from CSV
- `read_excel()` — specific columns/sheets from Excel with openpyxl engine
- `read_json()` — pandas DataFrame from JSON
- Full **NumPy/pandas-style docstrings** on all functions (Parameters, Returns, description)
- Proper `if __name__ == "__main__"` entry point
- Demonstrates professional code structure beyond just data science notebooks

---

## Skills Demonstrated

`Python` `pandas` `NumPy` `seaborn` `matplotlib` `Data wrangling` `Array operations` `Time series visualisation` `Software engineering` `Docstring documentation` `Module design`
