# Steps I Followed

**Goal:** Build the cost, revenue and profit calculations for Aimee's management financial review.

---

## Step 1: Open the file

1. Open `Adventure_Works_Profit_and_Margin.xlsx`.
2. Go to the **Jan-Dec** sheet. Each row is one product, with its wholesale cost and the number of items purchased.
3. The shipping cost per item ($5.00) is in cell **P1**.

---

## Step 2: Create the calculations in row 4

| Cell | What it shows | Formula | How it works |
|---|---|---|---|
| `G4` | Purchase Cost | `=F4*E4` | Items purchased × wholesale cost |
| `H4` | Total Shipping Costs | `=F4*$P$1` | Items purchased × shipping rate |
| `I4` | Total Costs | `=G4+H4` | Purchase cost + shipping |
| `J4` | Retail Price (per unit) | `=(E4+$P$1)*(1+0.5)` | (Wholesale cost + shipping per item) plus a 50% markup |
| `L4` | Revenue | `=K4*J4` | Items sold × retail price |
| `M4` | Profit | `=L4-I4` | Revenue − total costs |

### Tips that helped

- **Lock the shipping rate.** Use `$P$1`, with dollar signs, so the reference does not move when you copy the formula down.
- **Use brackets in the retail price.** The brackets make Excel add the shipping to the cost first, then apply the markup.

---

## Step 3: Copy the formulas down

1. Select cell **G4** and double-click the small square at its bottom-right corner (the AutoFill handle).
2. Repeat for **H4, I4, J4, L4 and M4**.
3. Check that each formula stops at row **200**, the last product row. Excel decides where to stop by looking at the filled cells to its left.

---

## Step 4: Calculate the overall profit margin

In cell **P3**, enter:

`=(L201-I201)/L201`

This is (total revenue − total costs) ÷ total revenue. It shows what percentage of sales turned into profit. The totals are already in row 201: total costs in `I201` and revenue in `L201`.

---

## Step 5: Check the results

| Metric | Result |
|---|---|
| Total costs (`I201`) | $75,066,320 |
| Revenue (`L201`) | $112,599,480 |
| Profit (`M201`, shown in `P2`) | $37,533,160 |
| Profit margin (`P3`) | 33.33% |

---

## Conclusion

I used simple formulas, an absolute reference and AutoFill to turn raw purchase data into a full cost, revenue and profit report. A 50% markup on cost produces a 33.33% profit margin, a useful reminder that markup and margin are different measures.
