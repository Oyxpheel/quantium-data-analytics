# quantium-data-analytics
Analysed chip purchasing behaviour across customer segments and evaluated the impact of a new store layout trial using Python, Pearson correlation and statistical testing
## Overview
This project was completed as part of the Quantium Data Analytics 
Virtual Internship on Forage. The analysis covers two tasks focused 
on retail chip category strategy for a supermarket client.

## Task 1 — Customer Segmentation & Purchase Behaviour
- Cleaned and merged transaction and customer datasets
- Extracted brand names and pack sizes from product names
- Analysed chip sales across customer segments by LIFESTAGE 
  and PREMIUM_CUSTOMER
- Key finding: Budget Older Families and Mainstream Young 
  Singles/Couples are the highest spending segments
- Kettle is the top brand across all segments
- 175g is the most popular pack size

## Task 2 — Trial Store Evaluation
- Evaluated whether a new store layout in trial stores 77, 86 
  and 88 led to significant sales uplift
- Used Pearson correlation combined with magnitude similarity 
  to match each trial store to a control store
- Applied independent t-tests to assess statistical significance
- Key finding: Store 88 showed significant uplift of +$342/month 
  (p=0.025). Stores 77 and 86 showed no significant change.

## Tools & Libraries
- Python
- Pandas
- Matplotlib
- Seaborn
- Scipy

## Files
- QUANTIUM.ipynb — Task 1 analysis
- QUANTIUM2.ipynb — Task 2 analysis
