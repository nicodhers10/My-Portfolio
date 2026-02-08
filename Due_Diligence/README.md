# Due Diligence Analysis for Fast-Food Chain Investment

This project presents an outside-in diligence framework using transaction-level data across nine restaurant chains to identify financially healthy investment candidates.

## Motivation

This work explores the application of alternative data sources in investment decision-making, particularly for private equity contexts. Transaction-level data, when combined with traditional financial metrics (revenue, margins, EBITDA, free cash flows), can enhance investment due diligence and support more informed capital allocation.

## Dataset

The analysis examines transaction data from nine restaurant chains: Chipotle, Panera Bread, Dunkin Donuts, Wingstop, Subway, Taco Bell, Jimmy John's, Sweetgreen, Shake Shack, and Burger King. The dataset spans 2019-2022.

Due to data size constraints, the dataset is not included in this repository. The data comprises four tables:
- **Transactions**: Order information including price, discounts, items, and quantities
- **Merchants**: Restaurant chain metadata and product offerings
- **Users**: Customer demographics including state, gender, and income bracket
- **Descriptions**: Item descriptions and categories

## Implementation

Analysis code is available in this [notebook](https://github.com/ndhers/My-Portfolio/blob/main/Due_Diligence/main.ipynb). Key outputs and visualizations are compiled in this [Excel file](https://github.com/ndhers/My-Portfolio/blob/main/Due_Diligence/output.xlsx). A non-technical summary report is available in this [document](https://github.com/ndhers/My-Portfolio/blob/main/Due_Diligence/Summary_and_Takeaways.docx).

## Analysis Framework

Metrics computed include:
- Quarterly order volume market share
- Quarterly revenue market share (by state and household income)
- Customer overlap analysis
- Cohort-based repurchase rate analysis

Customer overlap analysis (2022):

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/blob/cust_overlap.png)

Cohort analysis for Chipotle showing repurchase rates by join cohort:

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/blob/cohort.png)

## Investment Recommendation

While Dunkin Donuts demonstrates strong brand recognition and increasing revenue market share, the analysis recommends **Chipotle** based on:

1. **Market Leadership**: Dominant position in revenue market share, order volume, and customer count
2. **Geographic Strength**: Consistently among top performers by revenue in high-revenue states
3. **Income Segment Performance**: Leading revenue market share across all household income brackets
4. **Customer Retention**: Second-highest retention rate (behind only Dunkin Donuts), indicating effective customer engagement
5. **Brand Loyalty**: Highest proportion of exclusive customers with minimal overlap to competing chains

Detailed supporting analysis is available in the [output file](https://github.com/ndhers/My-Portfolio/blob/main/Due_Diligence/output.xlsx) and [summary report](https://github.com/ndhers/My-Portfolio/blob/main/Due_Diligence/Summary_and_Takeaways.docx).
