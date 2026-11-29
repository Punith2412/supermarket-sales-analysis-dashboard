# Supermarket Sales Analysis Dashboard

**Student:** Punith Kumar Patil M | **Tool used:** Microsoft Excel

## 1. Project overview
Rick, a Data Analyst Intern at a supermarket company, needs to help management see which product categories and outlets drive sales. The raw data made this hard, so I built one interactive Excel dashboard covering overall sales, category and outlet comparison, visibility vs sales, and statistical patterns. It is meant for the management team.

## 2. Dataset
- 8,523 rows × 12 columns (BlinkIT Grocery Data), 16 item types, 10 outlets, 4 outlet types, 3 location tiers, 3 outlet sizes.
- The brief asked for: (1) overall sales performance, (2) category and outlet-type comparison, (3) outlet performance and the visibility–sales relationship, (4) statistical analysis of sales.
- Original file is saved unedited in `data/BlinkIT_Grocery_Data.xlsx`.

## 3. Data preparation
- **Checks done:** no duplicate rows; no missing values except Item Weight (1,463 blanks); 526 records have Item Visibility = 0.
- **Cleaning:** Item Fat Content had 5 labels for 2 values (`Low Fat`, `LF`, `low fat`, `Regular`, `reg`), standardised to `Low Fat` and `Regular`.
- **Fields I created:** `Visibility Band` (5-point bands), `In_Filter`, `Sales_F`, `Visibility_F`, `Sales_for_Vis` (helper columns that make every KPI respond to the dropdown filters).
- **Treatment of special values:** Item Weight is not used in any KPI, so blanks were left as they are. Visibility = 0 is not realistic for a stocked item, so those 526 rows stay in sales totals and the average-visibility card, but are excluded from the visibility-vs-sales view and correlation.
- Sales is assumed to be in rupees (₹); the dataset does not state a currency.

## 4. KPI definitions
- Total Sales = SUM of Sales (filtered rows)
- Average Sales per Record = Total Sales ÷ number of records
- Average Visibility = AVERAGE of Item Visibility (all rows)
- Top-4 Category Share = (sum of the 4 largest Item Type totals) ÷ Total Sales
- Median / Std Dev / Q1 / Q3 = MEDIAN, STDEV, QUARTILE on Sales
- Outliers = records below Q1 − 1.5×IQR or above Q3 + 1.5×IQR
- Correlation = CORREL(Item Visibility, Sales) on rows with visibility > 0

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
1. Total sales are ₹12.02 L across 8,523 records; the average sale is ₹140.99 per record and average item visibility is 6.61%.
2. The top 4 item types (Fruits & Vegetables, Snack Foods, Household, Frozen Foods) give 50.6% of sales; the other 12 give 49.4%. Fruits & Vegetables is highest (₹1.78 L) and Seafood lowest (₹9.1 K).
3. Supermarket Type1 gives 65.5% of sales, but average sales per record are almost identical in every outlet type (₹139.80–₹141.68). Type1 wins on volume (5,577 records), not on higher-value sales. Tier 3 outlets contribute the most by location (39.3%).
4. Visibility has no relationship with sales: correlation is −0.006 and average sales stay around ₹135–₹145 in every visibility band.
5. Sales per record range from ₹31.29 to ₹266.89 (std dev ₹62.28, 44% of the mean) with no IQR outliers. Low Fat items give 64.6% of sales and lead in all 10 outlets.

## 7. Recommendations
1. Protect stock and shelf space for the top 4 item types, as they carry half of revenue (finding 2); test range cuts or promotions for the weakest types (Seafood, Breakfast, Starchy Foods).
2. Grow revenue by adding volume where the Type1 format works, since Type2, Type3 and Grocery Stores sell no more per item (finding 3).
3. Do not spend effort reshuffling item visibility to lift sales (finding 4); test pricing and promotions instead, and fix the 526 records where visibility is recorded as 0.

## 8. How to use the dashboard
Open `dashboard/Supermarket_Sales_Dashboard.xlsx`, sheet **Dashboard**. Three dropdown filters at the top (Outlet Type, Location Tier, Outlet Size) update every KPI card, chart and table. Choose `All` to reset. Supporting sheets: `Analysis` (all formulas) and `Cleaned_Data`. If cards look empty, click **Enable Editing** so Excel can calculate.

## 9. Limitations
- No date, customer or profit data, so no trend over time or margin analysis.
- Sales is assumed to be in ₹; no currency is given in the data.
- Filters are dropdown cells (not pivot slicers); findings text is written on the full dataset and does not change with filters.
- Item Fat Content shows "Low Fat" for non-food types (e.g. Household), a quirk of the source data.
