# UK Inflation and Interest Rate Dashboard

An interactive Power BI dashboard comparing UK inflation (CPI) with the Bank of England's Bank Rate, from January 2000 to December 2026.

![Dashboard page](images/dashboard.png)

## Key findings

- **10 months:** Inflation peaked at 11.1% in October 2022. Bank Rate reached its recent peak of 5.25% in August 2023, 10 months later.
- **63 of 71 months:** Inflation was above the 2% target in 63 of the 71 months from January 2021 to November 2026.
- **+1.0 percentage point:** Inflation rose from 2.6% in June 2026 to 3.6% by October. Bank Rate then rose from 3.75% to 4% in November.

![Findings page](images/findings.png)

## Data

- **CPI inflation:** Office for National Statistics, to November 2026
- **Bank Rate:** Bank of England, monthly averages, to December 2026

## Method

1. Combined both series into one monthly table.
2. Started both in January 2000, so the averages cover the same period.
3. Wrote DAX measures for the averages, months above target and time between peaks.
4. Plotted inflation, Bank Rate and the 2% target on one shared scale.

## Limits

The dashboard shows timing, not cause. Energy prices, wages and other factors also affect inflation, and rate changes take time to work.

## How to view it

Open the PDF, or download the .pbix file and open it in Power BI Desktop.

## Author

Tobi Paul Samuel
