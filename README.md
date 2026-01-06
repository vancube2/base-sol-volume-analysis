# base-sol-volume-analysis
Base SOL Volume Farming Analysis
#  Base SOL Volume Farming Analysis

> Finding: 99.79% of $15.6B in trading volume is wash trading for AERO incentives

[![Dune Dashboard](https://img.shields.io/badge/Dune-Dashboard-FF6B35?style=for-the-badge&logo=dune&logoColor=white)](https://dune.com/vancube_2/base-sol-volume-farming-analysis-complete-report)
[![Analysis Period](https://img.shields.io/badge/Analysis-40_Days-blue?style=for-the-badge)]()
[![Transactions](https://img.shields.io/badge/Transactions-2M+-green?style=for-the-badge)]()

##  Key Findings

| Metric | Value |
|--------|-------|
| Total Volume Analyzed | $15.6 billion |
| Wash Trading Volume | $15.59B (99.79%) |
| Organic Trading Volume | $32.9M (0.21%) |
| Wash Trading Addresses | 198 |
| Proven Realized Profits | $21,829 (on-chain verified) |
| Top 3 Address Control | 89% of wash volume |

##  Executive Summary

I analyzed all 2,023,309 transactions on the Base SOL token (contract: `0x311935cd80b76769bf2ecc9d8ab7635b2139cf82`) over 40 days to determine what percentage of trading volume is organic versus farmed for AERO incentives.

The Result: Only 0.21% of volume represents genuine trading activity. The remaining 99.79% is systematic wash trading by 198 addresses exploiting Aerodrome Finance's volume-based reward system.

## Methodology

### Data Source
- Platform: Dune Analytics
- Blockchain: Base (Ethereum L2)
- Time Period: Nov 26, 2025 - Jan 4, 2026 (40 days)
- Total Transactions: 2,023,309

### Classification Criteria

An address is classified as a "wash trader" if:
1. Total volume > 100 SOL (~$13,000 minimum)
2. Net position change < 1% of total volume

Why this works: Organic traders accumulate or sell (meaningful net change), while wash traders buy/sell equal amounts (near-zero net change).

### Verification
All findings are reproducible via [public Dune queries](https://dune.com/vancube_2/base-sol-volume-farming-analysis-complete-report) with transparent SQL code.

## Top Offenders

### Address #1: `0xb305...9219`
- Volume: $7.33B (47% of ALL volume)
- Transactions: 1,253,798
- Bot Activity: 22 transactions per minute, 24/7
- Net Change: 0.065%

### Address #2: `0x7c46...8309`
- Volume: $4.30B (28% of volume)
- AERO Earned: 26,611 tokens
- Proven Profit: $14,174 (sold 93% of AERO)
- Net Change: 0.002%

### Address #3: `0xecbe...96e6`
- Volume: $2.24B (14% of volume)
- AERO Earned: 13,379 tokens
- Proven Profit: $7,655 (sold 99.9% of AERO)
- Net Change: 0.0000000055%

## Proven Profitability

I traced AERO token rewards on-chain to confirm this is a profitable operation:

- Total AERO Received: 39,990 tokens
- Total AERO Sold: 38,116 tokens (95%)
- Cash Realized: $21,829
- Hourly Profit Rate: $20-32/hour

Key Insight: They immediately sold 95% of rewards, proving this is systematic farming for profit, not speculation.

## Timeline Analysis

![Volume Timeline](images/timeline.png)

Pre-Farming (Nov 26 - Dec 5): Near-zero volume

Farming Begins (Dec 6): Volume explodes from $0 to $480M in one day (AERO incentives launch)

Sustained Farming (Dec 6 - Jan 4): Consistent $200-650M daily volume with coordinated spikes

Conclusion: Trading is artificial and correlates exactly with incentive launch, not organic adoption.

##  Technical Skills Demonstrated

- Blockchain Data Analysis: Processing 2M+ on-chain transactions
- SQL Proficiency: Complex queries for pattern detection
- Statistical Analysis: Classification algorithms, net position calculations
- Data Visualization: Dune dashboards, charts, timelines
- DeFi Protocol Understanding: AERO incentive mechanisms, LP tokens
- Fraud Detection: Identifying wash trading patterns and bot activity

## Repository Structure

```
├── README.md              # This file
├── docs/
│   └── full-report.md    # Complete 2,450-word analysis
├── images/
│   ├── volume-chart.png
│   └── timeline.png
└── queries/
    └── dune-queries.md   # SQL queries used
```

## Links

- Interactive Dashboard: [Dune Analytics](https://dune.com/vancube_2/base-sol-volume-farming-analysis-complete-report)
- Full Report: [docs/full-report.md](docs/full-report.md)
- Base SOL Contract: [BaseScan](https://basescan.org/address/0x311935cd80b76769bf2ecc9d8ab7635b2139cf82)

## Key Insights

1. System Design Flaw: AERO rewards volume without considering net position changes, making it trivially exploitable
2. Bot Operations: Top address executes 22 transactions per minute for 40 days straight
3. Coordinated Farming: Top 3 addresses control 89% of wash volume, likely same entity
4. Misleading Metrics: $15.6B volume suggests deep liquidity, but true depth is 475x shallower

## What I Learned

This project taught me:
- Advanced SQL for blockchain analytics
- How DeFi incentive systems can be exploited
- The importance of designing metrics that resist gaming
- On-chain forensics for tracking fund flows
- Professional data presentation for stakeholders

## Contact

- Twitter: [@vancube_2](https://twitter.com/vancube_2)
- Dune: [vancube_2](https://dune.com/vancube_2)
- Email: [your-email]

## License

This analysis is provided for informational purposes using public blockchain data. MIT License.


Created by: @vancube_2 | Date: January 5, 2026 | Commissioned by: @vibhu
