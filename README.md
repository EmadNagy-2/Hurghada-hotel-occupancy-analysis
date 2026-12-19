# Hotel Occupancy Analysis | Hurghada 3-Star Hotel

A Power BI dashboard that explains **why a 3-star hotel in Hurghada loses occupancy in Q2 and Q3, and falls further than the market**, then turns the findings into five actions with a revenue scenario.

The report is built as a story in three pages: **The Problem**, **The Causes** and **Recommendations**.

## Business Problem
Occupancy drops sharply in the middle of the year, and the hotel falls further than the market does. Where is the gap, what causes it, and what can management do about it?

## Dataset
Monthly and quarterly data from October 2024 to September 2026, organized in seven tables: `Monthly`, `Quarterly`, `Markets`, `Channels`, `Complaints`, `MSRS` and `Recommendations`.

It covers hotel and market occupancy, ADR (average daily rate) and ADR index against competitors, RevPAR, source markets, booking channels, complaints, review scores and marketing spend.

## Tools
Power BI · DAX · Data Modeling · Data Storytelling

## Dashboard Preview

### 1. The Problem
<img width="1853" height="903" alt="Screenshot 2026-11-22 141517" src="https://github.com/user-attachments/assets/1c735e23-8e4e-4d44-a552-9b1cf2379b7a" />


### 2. The Causes
<img width="1815" height="801" alt="Screenshot 2026-11-22 141537" src="https://github.com/user-attachments/assets/da6b8d0c-8191-454c-837b-4bf91fd6a469" />


### 3. Recommendations
<img width="1841" height="827" alt="Screenshot 2026-11-22 141557" src="https://github.com/user-attachments/assets/6bcf0508-db61-4a1a-b0ef-1938ab95db01" />


## Key Insights

**The problem**
- Hotel occupancy falls in Q2 and Q3 2025 (48% and 54%), and it falls further than the market (61% and 67%).
- The average penetration index is **87.5** (100 = market share equal to the market).
- RevPAR drops from **$41** in Q1 2025 to **$25** in Q2 2025 and **$27** in Q3 2025.

**The causes**
- **Price:** the ADR index peaks at **125.7**, meaning the hotel is priced well above its competitors in weak months.
- **Source markets:** the Russian share of room nights falls to **17.4%**.
- **Service:** the review score drops to **7.1**, while competitors score about 8.0. There were 49 AC complaints in Q2 2025.
- **Bookings:** cancellations and no-shows peak at **23.2%** of bookings.
- **Marketing:** spend was cut by more than half compared with 2024.

## Recommendations
| Priority | Action | Evidence |
|---|---|---|
| 1 | Rate cuts of up to 5% and half-board packages in May, June and September only | ADR index 122 to 133 in those months |
| 2 | Diversify source markets, sign more tour operators, run a domestic summer and Eid campaign | Russia's share halved in Q2 and Q3 2025 |
| 3 | Preventive AC and pool maintenance before April, and monthly complaint review | 49 AC complaints in Q2 2025; review score 7.1 |
| 4 | Restore marketing to 2024 levels in shoulder months and grow direct bookings | Marketing spend cut by more than half |
| 5 | Deposits or non-refundable rates on OTA bookings in low season | 23.2% cancellations and no-shows in Q2 2025 |

## Revenue Scenario
Based on **$1.48M** room revenue from October 2025 to September 2026:

| Scenario | Impact |
|---|---|
| Hotel reaches 90% of market occupancy in its 7 weakest months | **+$42K (+2.8%)** room revenue |
| Same improvement in May, June and September 2026 only, at current prices | **+$29K** |
| Same three months with a 5% rate cut | **+$15K** (only +$6K with an 8% cut, so keep discounts small) |

> This is a scenario, not a forecast.

## Repository Structure
```
├── Dashboard/    Power BI report (.pbix)
├── Data/         Source data
└── Images/       Dashboard screenshots
```

## How to Open
Download the `.pbix` file from `Dashboard/` and open it with Power BI Desktop.

*Prepared by Emad Nagy, Data Analyst.*
