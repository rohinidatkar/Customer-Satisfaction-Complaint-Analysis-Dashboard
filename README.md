# Customer Satisfaction & Complaint Analysis Dashboard

Analysis of customer complaints by category, channel and resolution time, showing recurring issues, where customers wait longest, and how waiting time affects CSAT and repeat contacts.

**Skills demonstrated:** complaint handling through to closure, recurring-cause analysis, structured feedback for root-cause analysis, CSAT analysis, Python.

> **About the data:** this project uses **simulated data** (fixed random seed), because real customer data cannot be shared. The numbers illustrate the method and are **not real company results**.

## Results (2,000 simulated complaints over 6 months)

| Metric | Value |
|---|---|
| Complaints analysed | 2000 |
| Average resolution time (days) | 3.2 |
| Median resolution time (days) | 2.4 |
| Average CSAT (1-5) | 3.67 |
| Repeat-contact rate (%) | 23.0 |

![Pareto](charts/complaints_pareto.png)
![Resolution time by category](charts/resolution_time_by_category.png)
![Heatmap](charts/resolution_heatmap.png)
![CSAT and repeat contacts](charts/csat_repeat_by_wait.png)
![Monthly complaints](charts/complaints_monthly.png)

The notebook ends with findings and recommendations generated from the data.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook complaint_analysis_dashboard.ipynb
```

Choose **Run All**. Charts are saved to `charts/` and the dataset to `data/`.

## Using real data

Replace the simulated data cell with a read of your complaint export (`pd.read_csv`). The analysis and charts run unchanged.
