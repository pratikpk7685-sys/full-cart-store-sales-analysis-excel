# Full Cart Store Sales Analysis 2022 (Excel)

Excel dashboard analyzing 31,047 order lines of Full Cart Store sales in 2022, built to show which customers, states, channels and months drive sales.

![Image alt](https://github.com/pratikpk7685-sys/Road-accident-dashboard-excel/blob/cafb78cfce53da51f184ca360bc9728171fe989b/Accident%20Dashboard.png)
![Full Cart Store Annual Report 2022 dashboard](https://github.com/pratikpk7685-sys/full-cart-store-sales-analysis-excel/blob/320c7de36b43bf8a97e2773f807f6abf0d368ba2/Full%20Cart%20Store%20Anuual%20Report%202022%20Dashboard.png)

## Key findings

- **March** was the peak month, with ₹1.93M in sales and 2,819 order lines. Sales then fall through the year, and October to December make up only 23% of sales.
- **Women** account for 64% of sales and 69% of order lines. Men order less often but spend more per line (₹802 vs ₹629).
- **92%** of order lines were delivered. Cancelled, returned and refunded lines hold 6.9% of sales value (₹1.47M).
- **Maharashtra, Karnataka and Uttar Pradesh** together bring in 37% of sales.
- **Ages 30 to 50** place 51% of order lines, and women lead in every age group.
- **Amazon, Myntra and Flipkart** account for 80% of order lines.
- **Set** is the top category, with ₹10.51M (about 50% of sales).

## Business problem

Full Cart Store wants an annual sales report for 2022 to understand its customers and grow sales in 2023. The dashboard answers these questions:

1. Compare sales and orders in one chart
2. Which month has the highest sales and orders?
3. Who buys more, men or women?
4. What are the different order statuses?
5. Which are the top 10 states by sales?
6. How do age and gender relate to the number of orders?
7. Which channel and which category sell the most?

## Dataset

- Guided project from the Data Analytics Bootcamp by Grow Data Skills (Excel Class 3)
- 31,047 rows and 18 raw columns, covering orders from 2022
- Columns:
  - **Order:** index, Order ID, Cust ID, Date, Status, B2B
  - **Customer and location:** Gender, Age, Ship City, Ship Postal Code, Ship Country
  - **Product:** SKU, Category, Size, Qty
  - **Sales:** Channel, Currency, Amount
- The original data is kept untouched in the `Full cart Store` sheet. Cleaning and analysis were done on copies named `cleaned` and `data processing`.
- View-only copy of the workbook: [add your Google Sheet link here]

## Tools and skills

Excel: pivot tables, pivot charts, slicers, VLOOKUP, IF, TEXT, Find and Replace, dashboard design.

## Process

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

**Things to keep in mind**

- The 31,047 rows come from 28,471 distinct orders, so counts are order lines, not orders.
- The ₹21.18M sales total includes ₹1.47M that was later cancelled, returned or refunded. Delivered sales are ₹19.71M.
- Each month has only 3 order dates, so the monthly trend comes from a sample of days.
- The "Teenager" label covers ages 18 to 29, so read it as under 30.

## Recommendations

- Target women aged 30 to 50 in Maharashtra, Karnataka and Uttar Pradesh.
- Test premium offers for men, who spend about 27% more per order line.
- Focus ads, offers and coupons on Amazon, Myntra and Flipkart.
- Time big offers for January to April, and work on lifting October to December.
- Promote the Set category, which drives about half of sales.
- Reduce cancellations and returns, which hold 6.9% of sales value.

## Repository structure

```
full-cart-store-sales-analysis-excel/
├── README.md
├── data/
│   ├── raw/
│   └── data_dictionary.md
├── excel/
│   └── Full_Cart_Store_Dashboard.xlsx
├── images/
│   └── dashboard.png
└── presentation/
    └── Full_Cart_Store_Sales_Analysis.pdf
```

## How to open

Download `excel/Full_Cart_Store_Dashboard.xlsx` and open the `REPORTFULL` sheet. Use the Month and Category slicers to filter the dashboard.

## Credits

Thank you to Grow Data Skills for the Data Analytics Bootcamp and the guided project, and to my teachers Shailja Mishra and Shashank Mishra for teaching every lecture and guiding me step by step.

## Contact

Pratik Karande, aspiring Data Analyst

- LinkedIn: [linkedin.com/in/pratikkarande7685](https://linkedin.com/in/pratikkarande7685)
- GitHub: [github.com/pratikpk7685-sys](https://github.com/pratikpk7685-sys)

Slides designed by Pratik Karande with the help of Claude AI.
