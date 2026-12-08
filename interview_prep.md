# Interview Preparation

## Technical Questions

### 1. Explain a LEFT JOIN

A LEFT JOIN keeps every row from the left table and adds matching columns from the right table; where there is no match, those columns are NULL. An INNER JOIN keeps only matches. I use a left join when I must not lose rows from the main table. In my mobile-money project, transactions from an agent missing in the register stayed in the data with county "Unknown" instead of silently dropping that money. I check the row count before and after a join, because duplicates in the right table would multiply rows.

### 2. How do you handle missing data?

First I ask why it is missing and how much. If a little is missing, I may fill it; if a column is mostly empty, I may drop the column. For money, which is right-skewed, the median is safer than the mean because a few big values pull the mean up. Whatever I do, I record it: I flag filled values in their own column and list the step in a log, so nobody mistakes an estimate for a real value.

### 3. What is the difference between the mean and the median, and when do you use each?

Mean is the average, median is the middle value. Mean is sensitive to outliers, median is not. I use the mean for normally distributed data and the median for skewed data. In my capstone, online orders were right-skewed, so I reported the median of KES 7,733 instead of the mean of KES 8,200.

### 4. What does a p-value mean?

Refers to the chance of seeing a difference at least this big if there were really no difference. A small p-value, usually under 0.05, means the result is unlikely to be chance. It does not say how big or important the difference is, and it is not the probability that I am right. So I also report the effect size and a confidence interval. In my capstone, online orders were 22% higher, with a 95% interval of KES 6,015 to 9,451, and I still said it did not prove online causes bigger orders.

### 5. How would you investigate a sudden drop in sales?

I would work in order. (a) Check the data first: missing days, duplicates, a broken feed. (b) Define the drop: how big, since when, compared with the same period last year, so seasonality is removed. (c) Break it down by branch, channel, product and customer type to find where it happens. (d) Look at causes: stock-outs, price or promotion changes, holidays, competitors, lapsing customers. (e) Write up what I found, what I could not check, and a recommendation. In my data, January fell 44% from December, but year on year there was no drop: it was the season.

## Behavioural Questions (STAR)


### Story 1: Tell me about a time you solved a hard problem

**Situation:** the raw sales data for my capstone had hidden quality problems.

**Task:** make it trustworthy before analysing it.

**Action:** audited it against six quality dimensions, found problems under each, and wrote one reusable cleaning function that returns a log. Where a value might be genuine, such as 25 unusually large orders, I flagged it instead of deleting it.

**Result:** clean, reproducible data set with a 23-line log, and an honest note that including the flagged lines would change revenue by about 2%.


### Story 2: Tell me about a time you worked under pressure

**Situation:** revenue was up 54%, which looked like good news.

**Task:** find where the growth came from.

**Action:** I split revenue by when each customer joined.

**Result:** all the growth came from new customers, and earlier customers spent about 10% less. I changed my recommendations to put retention first.
