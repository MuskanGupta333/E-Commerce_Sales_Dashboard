# E-Commerce Sales Dashboard (Power BI)

Day 1 of my **5 Days, 5 Dashboards** series. A dashboard that shows where an online store's sales come from, what sells, how customers pay and which months make money.

![E-Commerce dashboard](dashboard.png)

## Business questions
- Which states and customers bring the most sales?
- Which product categories and sub-categories sell and earn the most?
- How do customers pay?
- Which months and quarters make a profit, and which make a loss?

## Dataset
Two CSV files joined on `Order ID`:

| File | Rows | Columns |
|---|---|---|
| `Orders.csv` | 500 orders | Order ID, Order Date, CustomerName, State, City |
| `Details.csv` | 1,500 order lines | Order ID, Amount, Profit, Quantity, Category, Sub-Category, PaymentMode |

Relationship: `Orders[Order ID]` (one) to `Details[Order ID]` (many).

## Headline numbers
| Total Amount | Total Quantity | Total Profit | Average Order Value |
|---|---|---|---|
| 438K | 5,615 | 37K | 876 |

## Key insights
- **Clothing is 63%** of quantity sold, followed by Electronics (21%) and Furniture (17%).
- **Cash on delivery is the top payment mode (44%)**, ahead of UPI (21%), debit card (13%), credit card (12%) and EMI (10%).
- **Maharashtra leads sales by state.**
- **Printers are the most profitable sub-category**, followed by Bookcases and Saree.
- **Profit was negative in four months:** May, July, September and December. January and November were the strongest.

## What I built
- 4 KPI cards, a Quarter slicer (Qtr 1 to Qtr 4) and a dropdown filter
- Amount by state, quantity by category and payment mode, amount by customer, profit by month and by sub-category

## Key measure
```DAX
AOV = DIVIDE(SUM(Details[Amount]), DISTINCTCOUNT(Orders[Order ID]))
```
**Lesson learned:** my first AOV was wrong because I divided by the number of order lines. Average order value must divide by **distinct orders**.

## Tools
Power BI Desktop, DAX, Power Query

## Files
- `E-Commerce Dashboard.pbix` (Power BI report)
- `Orders.csv`, `Details.csv` (data)
- `dashboard.png` (screenshot)

## How to open
Open the `.pbix` file in Power BI Desktop (free). If the data path breaks, go to Transform data → Data source settings and point both CSVs to your local copy.

## Limitations
The dataset is small (500 orders), so treat the patterns as a practice case, not a market-wide finding.

## Author
Muskan Gupta · [LinkedIn](https://www.linkedin.com/in/muskan-gupta-591671224) · [GitHub](https://github.com/MuskanGupta333)
