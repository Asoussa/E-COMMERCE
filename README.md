# E-Commerce SQL Practice

A set of MySQL queries that answer common e-commerce questions: who spends the most, which products earn the most, and how sales move over time.

> **Screenshot placeholder:** drop a screenshot of your query results here, for example `![Query results](images/results.png)`. The seven screenshots already in this repo are MySQL Workbench result grids.

## Data

There is no outside dataset. `e-commerce.sql` creates a database called `e_comm`, builds one table (`transactionn`) and inserts 10 sample orders by hand: customer ID, order ID, product, quantity, unit price, purchase date and country, spread over July 2022.

To be clear about what this is: it is a SQL practice file on a 10-row sample I typed myself, not an analysis of a real store. The queries are the point, not the numbers.

## Stack

MySQL, written and run in MySQL Workbench. The script uses `SET SQL_SAFE_UPDATES`, `DAYOFWEEK()`, `DAY()`, `COALESCE`, `RANK() OVER` and `ALTER TABLE`.

## What the queries cover

- **Setup and cleaning.** Create the table, insert the sample rows, fill null order IDs with 0, check for duplicated order IDs.
- **Filtering.** Orders from one country, orders where quantity times unit price is above 500, customers who bought more than three different products, a date range, and day-of-week filters.
- **Sorting.** Total spend per customer in descending order, the top two spenders, and a `RANK()` over total spend.
- **Aggregation.** Top 10 spenders, revenue per country, and the country with the highest average transaction value.
- **Product analysis.** Most purchased product by quantity, product with the highest revenue, and the three least popular products.
- **Time analysis.** Revenue per day in July 2022, and the single best day.
- **Advanced.** Add a `totalspend` column and fill it, average order value per country, and the most popular product inside each country.

## Results

No metrics here, only query output. Two things worth knowing if you read the file:

- The script ends with `TRUNCATE TABLE transactionn;`, so if you run it top to bottom the table is empty at the end and the result grids in the screenshots come back empty. Comment that line out if you want to keep the rows.
- MySQL counts Sunday as 1 in `DAYOFWEEK()`, so my weekend filter `IN (5, 6)` actually selects Thursday and Friday. Saturday and Sunday are 7 and 1. That is a bug I left in as a lesson; the correct filter is `IN (1, 7)`.

## How to run

1. Open `e-commerce.sql` in MySQL Workbench and connect to a local MySQL server.
2. Run the whole script, or step through it section by section with Ctrl+Enter on a selection.
3. Comment out the `TRUNCATE` line near the top if you want the 10 sample rows to stay in the table.
