# Excel Profit & Margin Calculations: Adventure Works Division Sales

An Excel case study that builds a complete cost, revenue and profit model for 197 product lines, ready for a management financial review.

**Tools:** Microsoft Excel · Formulas · Absolute references · AutoFill · Profit margin analysis

---

## Business Problem

Aimee at Adventure Works needs an Excel file for a management team financial review meeting. The worksheet tracks the items sold by one of the company's divisions, and it must show **costs, revenue and profit** for every product, plus the overall profit margin.

## Dataset

| Item | Detail |
|---|---|
| File | `Adventure_Works_Profit_and_Margin.xlsx` |
| Sheet | `Jan-Dec`: 197 product lines |
| Inputs | Product · Color · Category · Subcategory · Wholesale Cost · Items Purchased |
| Categories | Components (86), Bikes (41), Clothing (38), Accessories (32) |
| Assumptions | Shipping cost of **$5.00 per item** (cell `P1`) and a **50% markup**; all purchased items are sold |
| Data quality | No missing values |

## Formulas Built (row 4, copied down to row 200)

| Column | Calculation | Formula |
|---|---|---|
| G | Purchase Cost | `=F4*E4` |
| H | Total Shipping Costs | `=F4*$P$1` |
| I | Total Costs | `=G4+H4` |
| J | Retail Price (per unit) | `=(E4+$P$1)*(1+0.5)` |
| L | Revenue | `=K4*J4` |
| M | Profit | `=L4-I4` |
| P3 | Overall Profit Margin | `=(L201-I201)/L201` |

`$P$1` is an absolute reference, so the shipping rate stays fixed when the formulas are copied down with AutoFill.

## Results

| Metric | Value |
|---|---|
| Purchase cost | $70,764,991 |
| Shipping costs | $4,301,329 |
| **Total costs** | **$75,066,320** |
| **Revenue** | **$112,599,480** |
| **Profit** | **$37,533,160** |
| **Overall profit margin** | **33.33%** |

## Key Insights

- **Bikes drive the profit.** The 41 bike lines earn **$24.7M, or 66% of total profit**. Components add $11.4M (30%), while Clothing and Accessories together contribute under 4%.
- **Road Bikes and Mountain Bikes** are the top two subcategories, with $10.3M and $9.6M profit.
- **Best single line:** Road-150 Red, 48, with about $1.31M profit.
- **Markup is not margin.** A 50% markup on cost gives a **33.33% margin** (profit is 0.5 of cost, but revenue is 1.5 of cost), which is why every row, and the total, shows the same margin. To reach a 50% margin, the markup would need to be 100%.

## Data Notes

- `Items Purchased` contains fractional quantities (for example 3,952.25) in most rows. I kept them as supplied.
- The model assumes every purchased item is sold (`Items Sold = Items Purchased`), so profit shows the potential if everything sells, not actual sales.

## Repository Contents

| File | Description |
|---|---|
| `Adventure_Works_Profit_and_Margin.xlsx` | The completed workbook with all formulas |
| `Steps-I-Followed.md` | Step-by-step notes on building the calculations |
| `README.md` | Project overview and results |

## Skills Demonstrated

Financial formulas · Absolute vs relative references · AutoFill · Cost, revenue and profit modelling · Markup vs margin · Business-ready reporting

---

**Author:** Mohamed Bashier · Data Analyst · Power BI (PL-300) · Fabric Analytics Engineer (DP-600)
[LinkedIn](https://www.linkedin.com/in/mohamedbashirh-dabi)
