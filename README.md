# 🏫 School Fee Collection & Expenses Dashboard | Power BI

An interactive Power BI dashboard that shows a school's board **what was billed, what was collected, and where the money went** for the 2025 school year.

![School Fee Collection & Expenses Dashboard](Dashboard.JPG)

## 🎯 Business problem

The school tracked fees and expenses in separate spreadsheets, so management could not quickly see how much of the billed fees had actually been collected, which classes were behind, or how spending compared with collections each month.

## 📊 What the dashboard shows

| KPI / visual | Why it matters |
| --- | --- |
| Total Billed, Total Paid, Total Expenses | The headline position for the year |
| Collection rate | Share of billed fees actually collected |
| Total Expenses vs Total Paid by month | Shows months where spending runs ahead of collections (cash-flow risk) |
| Collection rate by class | Identifies which classes have the largest outstanding balances, for follow-up |
| Total Paid by payment method | M-Pesa, cash, cheque and bank transfer split, to support reconciliation |

Slicers let users filter by **class** and **date range**.

## 🗂️ Data

`Receipt Export 260916-260917_20260917085009.csv` is **sample data** in the same format as a school fee receipt export. It contains no real student or payment records.

## 🛠️ Tools

| Tool | Used for |
| --- | --- |
| Power Query | Cleaning and combining the fee receipt export and expense records |
| Power BI / DAX | Data model, KPI measures (billed, paid, collection rate) and visuals |
| Excel / CSV | Source exports from the school's fee system |

## 💡 Key insights

The collection rate was well below target, collections varied by class, and M-Pesa was the main payment channel. Monthly expenses spiked mid-year while collections stayed flat, which points to a cash-flow gap the board needs to plan for.

## ▶️ How to open

Install [Power BI Desktop](https://www.microsoft.com/power-bi/desktop) (free, Windows), download `school performance dashboard.pbix` from this repository and open it.

## 👩‍💼 Author

**Mary Nyamu**, Financial Data Analyst & Accountant · [LinkedIn](https://www.linkedin.com/in/mary-nyamu/) · [Portfolio](https://marynyamu.github.io/portfolio/)
