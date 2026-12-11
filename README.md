# Full Cart Store Sales Analysis 2022 | Excel Dashboard

Excel dashboard on 31,047 order lines of Full Cart Store sales in 2022, built to show which customers, states, channels and months drive sales.

**View the project:** [Excel workbook](https://github.com/pratikpk7685-sys/full-cart-store-sales-analysis-excel/blob/main/Full%20Cat%20Store%20Data%20And%20Dashboard.xlsx) · [Slides (PDF)](https://github.com/pratikpk7685-sys/full-cart-store-sales-analysis-excel/blob/main/Full%20Cart%20Store%202022%20Sales%20Analysis.pdf)

## 30-second summary

Sales are driven by women, adults aged 30 to 50, three states (Maharashtra, Karnataka and Uttar Pradesh) and three channels (Amazon, Myntra and Flipkart). Sales peak in March and fade toward year end, and 6.9% of sales value is lost to cancellations, returns and refunds.

![Full Cart Store Annual Report 2022 dashboard](https://github.com/pratikpk7685-sys/full-cart-store-sales-analysis-excel/blob/main/Full%20Cart%20Store%20Anuual%20Report%202022%20Dashboard.png)

## Business problem

Full Cart Store wants an annual sales report for 2022 to understand its customers and grow sales in 2023. The dashboard answers these questions:

1. Compare sales and orders in one chart
2. Which month has the highest sales and orders?
3. Who buys more, men or women?
4. What are the different order statuses?
5. Which are the top 10 states by sales?
6. How do age and gender relate to the number of orders?
7. Which channel and which category sell the most?

## Key findings and recommended actions


**Women buy the most.** Women bring in 64% of the sales, and about 7 out of every 10 items ordered are bought by women. People aged 30 to 50 place about half of all orders, and women order more than men in every age group. The store should aim its offers at women aged 30 to 50.

**Men spend more each time.** Men order less often, but they spend more on each item: ₹802 compared with ₹629 for women, which is about 27% more. The store could try special premium offers for men.

**Three states bring in the most money.** Maharashtra, Karnataka and Uttar Pradesh together bring in 37% of all sales, more than a third. The store should run local campaigns in these states.

**Three shopping sites do most of the work.** Amazon, Myntra and Flipkart handle 80% of the items ordered, which is 4 out of every 5. The store should spend its advertising money, offers and coupons on these three sites.

**Sales are best early in the year.** March was the best month, with ₹1.93M in sales. Sales then slowly drop, and October to December together make up only 23% of the year's sales. The store should plan its big offers for January to April and find ways to bring in more shoppers at the end of the year.

**One kind of product leads.** The "Set" category sells the most, with ₹10.51M, which is about half of all sales. The store should keep promoting this category.

**Some sales are lost after the order.** Out of every 100 items ordered, 92 were delivered. About 7 out of every ₹100 of sales (6.9%, or ₹1.47M in total) was cancelled, returned or refunded. The store should look for ways to reduce cancellations and returns.

## Dashboard walkthrough: why each chart

| Chart | Why I used it |
|---|---|
| Order vs Sale (columns and line) | Shows sales and order count together by month, so I can see whether they move together |
| Sale: Men vs Women (pie) | Shows each gender's share of total sales at a glance |
| Order Status (pie) | Shows how much of the business is delivered versus cancelled, returned or refunded |
| Sales: Top 10 States (horizontal bar) | Ranks states, and horizontal bars keep long state names readable |
| Orders: Age vs Gender (clustered columns) | Compares each gender side by side within every age group |
| Orders: Channels (pie) | Shows each channel's share of order lines |
| Month and Category slicers | Let a viewer filter every chart for one month or one category |

## Dataset and data source

- Dataset provided with the Data Analytics Bootcamp by Grow Data Skills (Excel Class 3). The business questions also came from the course. The cleaning, transformations, analysis and dashboard are my own work.
- 31,047 rows and 18 raw columns, covering orders from 2022
- Columns:
  - **Order:** index, Order ID, Cust ID, Date, Status, B2B
  - **Customer and location:** Gender, Age, Ship City, Ship Postal Code, Ship Country
  - **Product:** SKU, Category, Size, Qty
  - **Sales:** Channel, Currency, Amount
- The original data is kept untouched in the `Full cart Store` sheet. Cleaning and analysis were done on copies named `cleaned` and `data processing`.

## Tools and skills

**Excel:** pivot tables, pivot charts, slicers, VLOOKUP, IF, TEXT, Find and Replace, dashboard design.
**Skills shown:** data cleaning, data transformation, exploratory analysis, dashboard design, business insights.

<details>
<summary><b>Process: data cleaning and transformations</b></summary>

**Data cleaning** (31,047 rows before and after, none removed)

- Gender: M and W standardized to Men and Women
- Channel: misspelled names fixed, so 10 values became 7
- Qty: text values "One" and "Two" converted to 1 and 2
- Category: "Womenestern Dress", a side effect of an earlier replace, fixed to "Western Dress"
- Checked for blank values and duplicate rows: none found

**Transformations**

- **State:** added with VLOOKUP from a Location sheet, so sales can be read by state instead of by city
- **Month:** extracted from the order date with the TEXT function
- **Age Group:** under 30, 30 to 50 and over 50 (labelled Teenager, Adult and Senior on the dashboard)
- **Removed columns:** Currency and Ship Country (one value in every row) and Ship City (replaced by State)

</details>

<details>
<summary><b>Limitations to keep in mind</b></summary>

- The 31,047 rows come from 28,471 distinct orders, so counts are order lines, not orders.
- The ₹21.18M sales total includes ₹1.47M that was later cancelled, returned or refunded. Delivered sales are ₹19.71M.
- Each month has only 3 order dates, so the monthly trend comes from a sample of days.
- The "Teenager" label covers ages 18 to 29, so read it as under 30.
- Each finding looks at one dimension at a time. Combined segments, such as women aged 30 to 50 in the top three states, were not tested.

</details>

<details>
<summary><b>Repository structure</b></summary>

</details>

## How to open

Download `Full_Cart_Store_Dashboard.xlsx` and open the `REPORTFULL` sheet. Use the Month and Category slicers to filter the dashboard.

## Credits

Thank you to Grow Data Skills for the Data Analytics Bootcamp and the guided project, and to my teachers Shailja Mishra and Shashank Mishra for teaching every lecture and guiding me step by step.

## Contact

Pratik Karande, aspiring Data Analyst

- LinkedIn: [linkedin.com/in/pratikkarande7685](https://linkedin.com/in/pratikkarande7685))

Slides designed by Pratik Karande with the help of Claude AI.
