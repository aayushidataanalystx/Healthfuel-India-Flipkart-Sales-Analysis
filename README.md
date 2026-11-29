# Healthfuel India - Flipkart Sales Analysis

Excel analysis of Healthfuel India's Flipkart order data (1 April - 30 June 2026): overall sales, weekly trend, product performance and order status. The raw data came from a PDF, so a large part of the work was cleaning it.

## Business Questions

- How much did the business sell, and how did sales change week by week?
- Which products sell the most, and which sell the least?
- How much sales value is lost to returns and cancellations?

## Dataset

- 1,436 order lines, 14 weeks (Week 14 - Week 27), 97 products across 15 brands
- Columns: order date, week, order ID, product, brand, category, MRP, selling price, quantity, discount, GST %, sales value, order status
- Extracted from a PDF into Excel

## Data Cleaning

| Issue found | What was done |
| --- | --- |
| 437 rows had a stray "%" in the product name and many names had trailing spaces. This split 96 real products into 175 names. | Trimmed names and removed the "%". Now 97 products (96 + L-Carnitine). |
| 10 rows (L-Carnitine 60 Capsules) had columns shifted by the PDF conversion. Sales Value held the discount amount. | Re-aligned the columns and recalculated Sales Value as Selling Price x Quantity. Marked in the `Data Fix` column. GST % and status are unknown for these rows. |
| From 31 May, Order ID is truncated and Order Item ID is `0` for every row. | Not used for order counts after 31 May. Sales, units and order lines are used instead. |
| No fully duplicated rows. | - |

## Method

Summary tables in the workbook use `SUMIFS`, `COUNTIFS`, `MINIFS`/`MAXIFS` and `SUMPRODUCT` on the cleaned `Data` sheet, so they update when the data changes.

## Key Findings

- **Total sales value: 1,506,779** from 2,301 units. April 561,694, May 535,980, June 409,105.
- **Best week: Week 16** (138,468; about 19,800 per day). Weeks 14 and 27 are partial weeks and Weeks 24-25 each miss one day, so weeks are compared on sales per day.
- **Sales per day slowed** from about 18,000-19,800 in April to about 12,600-16,400 in June.
- **Top 5 products are 32.7% of sales:** Whey Protein 1kg Chocolate (163,528; 10.9% of total), Whey Protein 1kg Vanilla (115,730), Creatine Monohydrate 250g (76,099), Marine Collagen 200g (74,134), Probiotic 30 Capsules (62,547).
- **Bottom 5 products** (Brown Rice 1kg, Sugar Free Sweetener 500g, Keto Friendly Flour 500g, White Sesame Seeds 500g, Organic Cocoa Powder 250g) sold 1-2 units each: 2,243 in total, 0.15% of sales.
- **Protein is the largest category:** 354,674 (23.5% of sales).
- **Order status:** 89.8% of sales value is Delivered. Returned (43,986) and Cancelled (10,683) together are 54,669 (3.6%). Sales value excluding them is 1,452,110.

## Suggestions (based on this data)

- Keep the top sellers, especially the whey proteins, well stocked since they carry a third of sales.
- Review the slowest products: keep, bundle or discount them.
- Check why June is lower (stock, promotions, or incomplete data) before drawing conclusions.
- Look at which products are returned most, as a next step.

## Limitations

- Three months of data from one channel; no information on marketing, stock levels or competitor prices.
- Sales Value includes shipped, returned and cancelled orders, so net sales are lower (see `Month & Status`).
- Part of the PDF data needed repair; the repaired rows are listed above.

## Files

- `Healthfuel India - Flipkart Sales Analysis.xlsx` - sheets: Weekly Sales, Month & Status, Product Sales, Top & Bottom 5, Data Cleaning Notes, Data
- `Screenshots/` - screenshots of the summary sheets
- `README.md` - this file

## Tools

Microsoft Excel (data cleaning, SUMIFS / COUNTIFS summary tables)
