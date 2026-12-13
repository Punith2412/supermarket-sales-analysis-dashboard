![Supermarket Sales Analysis Dashboard Banner](assets/banner.svg)

# Supermarket Sales Analysis Dashboard

**Live Dashboard:** [https://punith2412.github.io/supermarket-sales-analysis-dashboard/](https://punith2412.github.io/supermarket-sales-analysis-dashboard/)

**Student:** Punith Kumar Patil M | **Tool used:** Microsoft Excel & Interactive Web Showcase

---

## Dashboard Preview

![Supermarket Sales Analysis Dashboard Preview](assets/preview.svg)

![Excel Dashboard Screenshot](screenshots/dashboard.png)

---

## 1. Project Overview

Rick, a Data Analyst Intern at a supermarket company, needs to help management see which product categories and outlets drive sales. The raw data made this hard, so I built one interactive Excel dashboard covering overall sales, category and outlet comparison, visibility vs sales, and statistical patterns. It is meant for the management team.

---

## 2. Dataset

- 8,523 rows × 12 columns (BlinkIT Grocery Data), 16 item types, 10 outlets, 4 outlet types, 3 location tiers, 3 outlet sizes.
- Covers: (1) overall sales performance, (2) category and outlet-type comparison, (3) outlet performance and the visibility-sales relationship, (4) statistical analysis of sales.
- Original file is saved unedited in `data/BlinkIT_Grocery_Data.xlsx`.

---

## 3. Data Preparation

- **Checks done:** No duplicate rows; no missing values except Item Weight (1,463 blanks); 526 records have Item Visibility = 0.
- **Cleaning:** Item Fat Content standardized to `Low Fat` and `Regular`.
- **Calculated fields:** `Visibility Band` (5-point bands), `In_Filter`, `Sales_F`, `Visibility_F`, and `Sales_for_Vis` helper columns for dynamic KPI response.

---

## 4. Live Web Dashboard

Explore the interactive showcase and KPIs live on GitHub Pages:  
👉 **[Launch Supermarket Sales Analysis Dashboard](https://punith2412.github.io/supermarket-sales-analysis-dashboard/)**
