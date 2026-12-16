# Retail Analytics Dashboard

**By Anwesha Sen**

An interactive, single-page retail analytics dashboard that turns Superstore order data into clear, decision-ready views of sales, profit, customers, products and regions. Every chart and KPI recalculates instantly from the filters, so a stakeholder can move from a headline number to the segment, category or city driving it in seconds.

## Live dashboard

**https://asanwesha.github.io/retail-analytics-dashboard/**

No installation or build step is needed — the dashboard is a self-contained `index.html` published with GitHub Pages. Open the link above, or download `index.html` and open it in any modern browser.

## What the dashboard shows

- **KPI header** — total sales, total profit, profit margin, order lines, unique orders, customers, average order value and average discount.
- **Interactive slicers** — filter by year, region, customer segment, product category, ship mode and state, and search by product or customer name. All KPIs, charts, tables and insights update together.
- **Sales trend** — monthly sales over time, with profit available in the same view, to reveal seasonality and growth patterns.
- **Category and sub-category performance** — sales and profit across Furniture, Office Supplies and Technology, down to sub-categories such as Tables, Bookcases, Phones and Copiers, including loss-making lines.
- **Regional and city analysis** — sales by region and the top cities, showing where demand and profitability are concentrated.
- **Customer segment analysis** — Consumer, Corporate and Home Office behaviour, so marketing and account effort can be matched to how each segment buys.
- **Discount and shipping views** — how discount bands and ship modes relate to profit, highlighting where discounting destroys margin.
- **Product tables** — top products by sales and by profit, plus a detailed, sortable order-line table with CSV download of the filtered data.
- **Region x category heatmap and auto-insights** — a compact cross-view of performance, with generated observations that summarise what the current filter selection is showing.

## Data source

The dashboard is built on the **Kaggle Superstore dataset**: https://www.kaggle.com/datasets/ushakamatham/superstore

The data covers **9,994 order lines** and **5,009 orders** from **January 2015 to December 2018**, for **793 customers** across **49 US states** and around **1,850 products** in three categories (Furniture, Office Supplies, Technology). Each order line records the order and ship dates, ship mode, customer segment, region, state and city, product category and sub-category, sales, quantity, discount and profit. The figures are provided for analysis and learning; they describe the sample Superstore business in the dataset, not a live retailer.

## Industry use

This is the same kind of analysis retail and e-commerce teams use every week:

- **Merchandising and category management** — spot high-sales but low-profit sub-categories, review assortment, and decide where to promote, reprice or delist.
- **Pricing and promotions** — test whether deeper discounts actually grow profitable sales, and set discount guardrails by category.
- **Regional and store planning** — compare regions and cities to prioritise inventory, staffing, delivery capacity and local marketing.
- **Customer and segment strategy** — understand how Consumer, Corporate and Home Office customers differ in order value and product mix, and tailor offers and service levels accordingly.
- **Operations and fulfilment** — see how ship mode relates to order profile and margin, informing delivery promises and cost control.
- **Executive reporting** — give non-technical stakeholders one filterable page for trading meetings instead of static spreadsheets, with a CSV export for deeper follow-up.

## Link to NUS training

This project applies themes from my **NUS training** to a realistic retail dataset:

- **Purchase behaviour** — segment, region, category and discount views show *who* buys *what*, where, and at what margin, the starting point for understanding customer purchase behaviour rather than just total revenue.
- **Sales patterns** — the monthly trend, category mix and regional heatmap surface seasonality, growth and concentration patterns that a business would use for forecasting and planning.
- **ETL thinking** — the raw Kaggle file was treated as a source system extract: fields were checked and standardised (dates, categories, segments, regions), measures such as margin, average order value and average discount were derived consistently, and the cleaned, modelled data was loaded into a presentation layer — the dashboard — where filters act like the query layer over the prepared data. Keeping the transformation logic separate from the visuals mirrors how an ETL pipeline feeds a BI report in industry.

## How to use it

1. Open the live link above.
2. Use the slicers at the top to narrow the view (for example, one year, region or category) and watch every KPI and chart update.
3. Search for a product or customer to focus the tables, sort the detailed table, and download the filtered rows as CSV for your own analysis.
4. Use **Reset** to return to the full 2015-2018 view.

## Repository contents

- `index.html` — the complete dashboard (data, styling and interactivity in one file), served by GitHub Pages from the `main` branch root.
- `README.md` — this document.

## Author

Anwesha Sen — retail analytics portfolio project based on the Kaggle Superstore dataset.
