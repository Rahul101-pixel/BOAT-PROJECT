# BOAT-PROJECT

# boAt Sales & Returns Dashboard (Power BI)

I built this 3-page Power BI dashboard to explore boAt's sales, revenue, and return data. The goal was to make it easy to check overall performance, see where money is actually coming from, and figure out why products are being returned.

I added page navigation buttons, a quick Clear all Filter button, and slicers for Year, Gender, Order Status, Review, Refund Status, and Color so anyone opening the report can dig into the numbers without messing around with filters.

## Quick Numbers

| Metric | Value | Notes |
| --- | --- | --- |
| Total Customers | 12K | Across major Indian cities |
| Total Orders | 22.00K | 89.06K units ordered |
| Total Products | 379 | Across 10 categories |
| Net Revenue | $125.1M | $37.72M from weekends |
| Total Returns | 4.50K | $9.95M return amount |
| Return Rate | 20.45% | Mostly in BoatProduct |

## What Stood Out (Key Insights)
* Amazon carries most of the sales: Amazon brings in $79M, which is around 63% of total net revenue. Quick Commerce ($19M) and Flipkart ($10M) come next, while the official boAt website sits at $9M.
* Big drop after August: Revenue holds pretty steady between $11.6M and $12.9M from January to August, then falls to $8.1M in September and down to $5.8M-$6.3M for the rest of the year. Returns follow the same drop-off, falling from ~430-478 a month down to ~220-235 in Q4.
* Returns are high (20.45%): Most of the returns come from the BoatProduct category (~2.2K returns). The main reasons people send items back are defective products, wrong items shipped, battery problems, and poor quality.
* UPI is the go-to payment method: 44.43% of net revenue comes through UPI, easily beating Credit Cards (19.54%), Debit Cards (14.84%), Wallets (10.77%), and Cash on Delivery (10.42%).
* Weekends matter: About 30% of net revenue ($37.72M) happens on weekends, which makes it the best window for promos or launches.

## What's Inside the Report

### 1. Executive Overview
The big-picture page. It covers top-selling products (Rugby Plus, TRebel BassHeads 152, TRebel BassHeads 100, TRebel Airdopes 141, and Watch Storm - Captain America), product and revenue breakdown by category, monthly revenue trends, and a treemap showing customer distribution across Indian cities like Hyderabad, Jaipur, Kolkata, New Delhi, Pune, Gurugram, Mumbai, and Bengaluru.

### 2. Financial Overview
Breaks down the money side: Net Revenue, Return Amount, Weekend Revenue, Average Revenue ($2.20K), and total order quantity. It shows how each sales platform performs, lists the top-spending customers, breaks down payment methods, and maps revenue by category and month.

### 3. Product & Return Report
Focused entirely on product volume and returns. It compares total products vs. total returns by category, tracks monthly return spikes, and includes a matrix of exact return reasons (Wrong item shipped, Battery issue, Defective product, Poor quality, Inaccurate step counter, Bluetooth not working, Screen issues, and Damaged in transit).

## Built With
* Power BI Desktop (data modeling, DAX measures, interactive visuals)
* Custom navigation buttons and multi-select slicers
