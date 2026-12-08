# Zepto Data Analysis (SQL)

Cleaning and analysing a quick-commerce product catalogue in MySQL to answer pricing, discount and stock questions.

## What this project does
Zepto lists thousands of grocery products with price, discount, weight and stock status. The raw export had a zero-price record and prices stored in paise, which makes any revenue or price comparison wrong. This project cleans the data and answers 8 business questions about discounts, stock, revenue and weight.

## Data
`zepto.csv` has 3,732 product records across 14 categories.
Columns: category, name, mrp, discountPercent, availableQuantity, discountedSellingPrice, weightInGms, outOfStock, quantity.

## How it was built
All steps are in `zepto sql.sql` (MySQL):
1. Loaded the CSV into a `zepto_data` table and checked row count.
2. Checked every column for nulls, listed the distinct categories, and counted in-stock vs out-of-stock products.
3. Found product names that appear more than once.
4. Removed the zero-price record (safe-updates switched off for the delete, then back on).
5. Converted `mrp` and `discountedSellingPrice` from paise to rupees.
6. Wrote 8 queries using `GROUP BY`, `HAVING`, `CASE WHEN`, aggregates and calculated columns.

## Questions answered
1. Top 10 products by discount percentage.
2. High-MRP products (above Rs 300) that are out of stock.
3. Estimated revenue per category (price x available quantity).
4. Products with MRP above Rs 500 and discount below 10%.
5. Top 5 categories by average discount.
6. Price per gram for products of 100 g and above, sorted by best value.
7. Weight segments: Low (under 500 g), Medium (500 g to under 1 kg), Bulk (1 kg and above).
8. Total inventory weight per category.

## Findings
- 453 of 3,731 products (12.1%) were out of stock after cleaning.
- Fruits & Vegetables had the highest average discount at 15.5%; Meats, Fish & Eggs was next at 11.0%.
- 38 distinct products priced above Rs 500 carried a discount under 10%.
- Most of the catalogue is small-pack: 2,833 products under 500 g, 559 between 500 g and 1 kg, 339 at 1 kg or more.

## Impact
Cleaning the price units and removing the bad record makes the discount, revenue and price-per-gram numbers usable. The queries point to where stock gaps sit and which categories lean on discounts.

## Tools
MySQL, SQL (aggregations, GROUP BY, HAVING, CASE WHEN, calculated fields), Excel/CSV for the raw data.
