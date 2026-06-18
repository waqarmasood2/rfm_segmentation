# Part 2: RFM Segmentation & Retention Strategy

**Course Assignment — Part 2 of 2**  
**Dataset:** Beauty & Personal Care E-Commerce  
**Snapshot Date:** 2025-09-30 | **Customers Analysed:** 2,400

---

## Repository Structure

```
├── rfm_segmentation.ipynb     # Main analysis notebook
├── segments.csv               # Final segment assignments with features
├── retention_strategy.md      # Segment definitions + retention actions + budget plan
├── manual_review_cases.md     # 10 non-obvious customers with detailed reasoning
├── requirements.txt           # Python dependencies
├── README.md                  # This file
└── charts/
    ├── 01_segment_distribution.png
    ├── 02_rfm_heatmap.png
    ├── 03_behavioural_signals.png
    ├── 04_churn_by_segment.png
    └── 05_rfm_scatter.png
```

---

## How to Run

```bash
pip install -r requirements.txt

# Place all dataset CSVs in the same folder:
# orders.csv, customers.csv, support_tickets.csv,
# web_events_snapshot.csv, churn_labels.csv, intervention_history.csv

mkdir -p charts
jupyter notebook rfm_segmentation.ipynb
```

---

## Datasets Used

| File | Description |
|---|---|
| `orders.csv` | 10,009 order records — core RFM source |
| `customers.csv` | 2,400 customer profiles (tier, channel, category) |
| `support_tickets.csv` | 1,921 tickets — complaint volume & sentiment |
| `web_events_snapshot.csv` | Sessions, cart activity, campaign clicks (30d) |
| `churn_labels.csv` | 60-day churn ground truth labels |
| `intervention_history.csv` | Past campaign touchpoints |

---

## Segmentation Approach

### RFM Features (from `orders.csv`)
| Feature | Definition |
|---|---|
| Recency | Days since last order relative to snapshot (2025-09-30) |
| Frequency | Total number of orders placed |
| Monetary | Total gross spend (₹) |

Each dimension scored 1–5 via quintile binning. Composite RFM Score = R + F + M (range: 3–15).

### Non-RFM Signals (≥ 2 required)
| Signal | Source | Role |
|---|---|---|
| `return_rate` | orders.csv | Product satisfaction |
| `avg_discount` | orders.csv | Price sensitivity |
| `ticket_count` | support_tickets.csv | Service friction |
| `avg_sentiment` | support_tickets.csv | Complaint tone |
| `sessions_30d` | web_events_snapshot.csv | Engagement level |
| `campaign_clicks_30d` | web_events_snapshot.csv | Campaign responsiveness |

---

## Segments (7 total)

| Segment | Count | Avg Monetary | Churn Rate |
|---|---|---|---|
| Champions | 324 | ₹5,722 | 0% |
| Loyal Customers | 552 | ₹3,054 | 23% |
| High-Value but Unhappy | 366 | ₹5,419 | 42% |
| At-Risk | 468 | ₹1,999 | 100% |
| New Customers | 421 | ₹1,531 | 27% |
| Discount-Sensitive | 15 | ₹1,364 | 60% |
| Dormant | 254 | ₹1,269 | 100% |

---

## Campaign Budget Prioritisation (₹5,00,000 budget)

| Priority | Segment | Budget |
|---|---|---|
| 1 | High-Value but Unhappy | ₹1,50,000 |
| 2 | At-Risk | ₹1,00,000 |
| 3 | Loyal Customers | ₹1,00,000 |
| 4 | New Customers | ₹80,000 |
| 5 | Champions | ₹40,000 |
| 6 | Dormant | ₹20,000 |
| 7 | Discount-Sensitive | ₹10,000 |

Full rationale: [`retention_strategy.md`](retention_strategy.md)

---

## Key Findings

- **High-Value but Unhappy** customers have nearly identical spend to Champions (₹5,419 vs ₹5,722) but 42% churn risk — the highest-ROI retention target.
- **At-Risk and Dormant** both have 100% predicted churn — win-back campaigns are the only lever.
- **Champions** are self-sustaining — low-cost recognition campaigns only, no heavy discounts.
- **New Customers** with high first-order AOV (e.g., CUST00019 with ₹2,719 in 3 orders) should be fast-tracked to Loyal treatment.

---

*This repository is Part 2 and is fully self-contained. No other repository is required to evaluate it.*
