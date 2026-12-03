### About the project
This project analyzes a dataset of Neverland residents using Excel. The goal is to calculate each resident's age, age group, income and expense categories and balance, and to visualize the age distribution by city.

### File structure
| Sheet | Description |
|-------|-------------|
| `Summary` | Tasks, summary table and bar (column) chart |
| `Raw` | Raw data (~1,000 residents): first name, last name, date of birth, city, monthly income, monthly expenses and calculated columns |

### Tasks
1. Calculate the **Age** column (based on date of birth).
2. Fill in the **Age Category** column:
   `0=<20`, `20=<30`, `30=<40`, `40<=60`, `60<=…`
3. Build a table of resident counts by **City (rows) × Age Category (columns)** and a bar chart with **data labels** based on it.

### Additional calculations
- **Income category** and **Expense category** (AZN ranges)
- **Balance** = Monthly income − Monthly expenses
- **Balance type**: Positive / Negative / Zero

### Excel functions used
`ROUNDDOWN`, `TODAY`, nested `IF`, `COUNTIFS` / Pivot Table, Bar Chart

> Note: Age is calculated with `TODAY()`, so it updates automatically every time the file is opened.

### How to use
1. Download the file and open it in Excel.
2. Review the calculated columns in the `Raw` sheet.
3. See the table and chart in the `Summary` sheet.
