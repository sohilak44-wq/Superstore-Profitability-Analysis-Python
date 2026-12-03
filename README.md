# Superstore Sales & Profitability Analysis (Python EDA)

## 📌 Project Overview
This project performs an end-to-end Exploratory Data Analysis (EDA) on the **Sample Superstore** retail dataset using Python. Beyond tracking overall sales volume, the analysis focuses on **Root Cause Analysis (RCA)** to uncover why certain high-selling product lines and regions generate net losses, and provides actionable recommendations to protect profit margins.

---

## 🎯 Business Objectives
1. Identify top-performing customer segments, regions, and product categories by revenue and profit.
2. Detect profit leakage across regions, states, and sub-categories.
3. Evaluate the impact of discounting strategies on overall profitability and profit margins.
4. Provide data-driven recommendations to optimize pricing, discounting, and product focus.

---

## 🛠️ Tools & Libraries
* **Python** (Google Colab)
* **Pandas** – Data cleaning, aggregation (`groupby`, `pivot_table`, `.agg()`), and feature engineering (`Profit Margin %`).
* **Matplotlib & Seaborn** – Data visualization (Bar charts, Pie charts, Heatmaps, Line plots).

---

## 🔍 Key Findings

### 1. Sales Distribution
* **Customer Segments:** The **Consumer** segment drives the majority of revenue (**50.6%**), followed by **Corporate** (**30.7%**) and **Home Office** (**18.7%**).
* **Categories & Regions:** **Technology** is the highest-grossing category, and the **West** region leads overall sales, followed by **East**, **Central**, and **South**.

### 2. Regional & Category Profitability
* A Region-by-Category profit heatmap revealed that **Furniture in the Central region** is the only combination generating a net loss (**-$2,906**).
* Top profit-generating combinations are **Office Supplies in the West ($52,528)** and **Technology in the East ($47,462)**.
* At the state level, losses are heavily concentrated in states such as **Texas** and **Ohio**.

### 3. Sub-Category Root Cause Analysis (Sales vs. Profit vs. Discount)
* **Major Profit Drains:**
  * **Tables:** Generated **$206,965** in sales but suffered a net loss of **-$17,725** (driven by an average discount of **26%**).
  * **Bookcases:** Generated **$114,880** in sales with a net loss of **-$3,473** (average discount of **21%**).
  * **Supplies:** Lost **-$1,189** despite a low average discount (**8%**), indicating a base pricing or supplier cost issue rather than over-discounting.
* **The High-Sales, Low-Margin Trap:** **Machines** generated **$189,239** in sales but yielded only **$3,385** in profit (**1.8% profit margin**) due to an aggressive **31%** average discount.
* **Top Profit Drivers:** **Copiers** ($55,618 profit, **37.2% margin**), **Phones** ($44,516), **Accessories** ($41,937), and **Paper** ($33,944 profit at just a **7%** average discount).

---

## 💡 Business Recommendations
1. **Cap Discounts at 20%:** Implement strict approval workflows for discounts exceeding 20%, particularly on **Tables**, **Bookcases**, and **Machines**, where excessive discounting directly erodes margins.
2. **Audit Pricing & Costs for Supplies:** Since `Supplies` loses money even at an 8% discount, review vendor contracts, shipping costs, and base pricing.
3. **Investigate Central Region Furniture Operations:** Re-evaluate regional promotions and logistics costs in the Central region (especially **Texas**) to reverse the -$2,906 loss.
4. **Scale High-Margin Winners:** Shift marketing and bundling efforts toward high-margin sub-categories like **Copiers**, **Accessories**, and **Paper**.
