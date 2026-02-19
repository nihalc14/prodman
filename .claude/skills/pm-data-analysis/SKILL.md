---
name: pm-data-analysis
description: "Analyze product data using cohort analysis, funnel analysis, retention curves, and metric decomposition. Turn data into decisions with practical SQL patterns."
user-invocable: true
argument-hint: "[data question, metric to analyze, or analysis challenge]"
---

# Data Analysis for Product Managers

Help the user analyze product data, diagnose metric movements, and build analytical habits that drive better decisions.

## When to Use

- Investigating why a metric changed (up or down)
- Building cohort or funnel analyses for a product review
- Setting up retention analysis for a new feature or product
- Designing a product analytics dashboard
- Understanding which user segments are most valuable

## Step 1: Cohort Analysis

### What It Is
Group users by a shared characteristic (usually signup date) and track their behavior over time.

### How to Build a Cohort Table
```
         Month 0   Month 1   Month 2   Month 3   Month 4
Jan '26   100%      45%       35%       30%       28%
Feb '26   100%      48%       38%       32%       —
Mar '26   100%      42%       33%       —         —
Apr '26   100%      50%       —         —         —
May '26   100%      —         —         —         —
```

### What to Look For
- **Improving cohorts**: Later cohorts retain better → product is getting better
- **Declining cohorts**: Later cohorts retain worse → something broke or new users are lower quality
- **Flat across cohorts**: Retention is stable → focus on acquisition or activation
- **Seasonality**: Some months consistently better/worse → external factors

### SQL Pattern: Cohort Retention
```sql
-- Group users by signup month, track activity in subsequent months
-- Key: DATE_TRUNC('month', first_active_date) AS cohort_month
-- Then: DATEDIFF('month', cohort_month, activity_month) AS month_number
-- Output: cohort_month | month_number | retention_rate
```

## Step 2: Funnel Analysis

### Building a Funnel
```
Stage 1: Visit landing page     → 10,000 users (100%)
Stage 2: Click "Sign Up"        →  2,500 users (25%)
Stage 3: Complete registration   →  1,800 users (18%)
Stage 4: Complete onboarding     →    900 users (9%)
Stage 5: Perform core action     →    540 users (5.4%)
Stage 6: Return on Day 7         →    270 users (2.7%)
```

### Finding Drop-Off Points
```
Biggest drops:
- Stage 1→2: 75% drop → Landing page isn't compelling enough
- Stage 3→4: 50% drop → Onboarding is too complex (Ability issue)
- Stage 5→6: 50% drop → Not forming habit (no Cue/Routine/Reward)
```

### Funnel Optimization Priority
Focus on the stage with: **Largest absolute drop x Easiest to fix**

| Stage | Drop-off | Users Lost | Difficulty to Fix | Priority |
|-------|----------|-----------|-------------------|----------|
| Landing → Signup | 75% | 7,500 | Medium | 2 |
| Signup → Onboarding | 50% | 900 | Low | 1 ← Fix first |
| Core action → D7 | 50% | 270 | High | 3 |

### SQL Pattern: Funnel Query
```sql
-- COUNT(DISTINCT CASE WHEN [stage_event] THEN user_id END) for each stage
-- Filter by date range, output stage counts and conversion rates
```

## Step 3: Retention Curves

### How to Read Retention Curves
```
100% ─┐
      │╲
      │ ╲
      │  ╲___________  ← FLATTENING: PMF exists
      │
      │╲
      │ ╲
      │  ╲
      │   ╲
      │    ╲___ → 0   ← DECLINING TO ZERO: No PMF
```

### Retention Benchmarks (by product type)
| Product Type | D1 | D7 | D30 | D90 |
|-------------|-----|-----|------|------|
| Social/messaging | 40-60% | 25-35% | 15-25% | 10-15% |
| SaaS tools | 30-50% | 20-30% | 15-25% | 10-20% |
| E-commerce | 15-25% | 8-15% | 5-10% | 3-8% |
| Gaming (casual) | 30-40% | 12-18% | 5-10% | 2-5% |
| Marketplace | 20-30% | 10-20% | 8-15% | 5-10% |

### Revenue Retention (SaaS)
NRR = (Starting MRR + Expansion - Contraction - Churn) / Starting MRR x 100. Target >100% (expansion > churn). Best-in-class >120%.

## Step 4: Segmentation Analysis

### How to Segment for Insights
1. Pick a behavior metric (retention, revenue, engagement)
2. Segment by a candidate attribute (acquisition channel, company size, use case)
3. Compare the metric across segments
4. Find segments where behavior differs significantly

### Useful Segmentation Dimensions
| Dimension | Examples | What It Reveals |
|-----------|---------|-----------------|
| Acquisition channel | Organic, paid, referral, direct | Channel quality differences |
| Company size | SMB, mid-market, enterprise | Product-market fit by segment |
| Use case / JTBD | Project mgmt, reporting, collaboration | Which jobs retain best |
| Geography | NA, EMEA, APAC | Regional product-market fit |
| Activation status | Activated vs not | Impact of onboarding |
| Engagement tier | Casual, Core, Power | Revenue and retention patterns |

### SQL Pattern: Segmented Retention
```sql
-- JOIN users with activity, GROUP BY segment dimension
-- Calculate retention_rate = active_in_period / total_in_cohort per segment
```

## Step 5: Metric Decomposition (RCA)

When a metric changes, decompose it to find the root cause:

### Process
```
1. WHAT changed? → Identify the metric and magnitude
2. WHEN did it change? → Pinpoint the date/period
3. WHERE in the funnel? → Which stage or lever moved?
4. WHO is affected? → Which segment changed?
5. WHY? → External event, product change, or data issue?
```

### Worked Example
```
Problem: Weekly signups dropped 20% last week.

Decomposition:
Signups = Visitors x Conversion Rate
├── Visitors: Down 25% ← PRIMARY DRIVER
│   ├── Organic: Flat
│   ├── Paid: Down 40% ← ROOT CAUSE
│   │   └── Ad spend was reduced for budget reasons
│   └── Referral: Flat
└── Conversion Rate: Up 5% (actually improved)

Root cause: Marketing reduced ad spend. Signups dropped
proportionally. Conversion rate actually improved slightly.
Action: Coordinate with marketing on spend changes.
```

## Step 6: Build Effective Dashboards

### Product Health Dashboard Layout
```
## Tier 1: Check Daily (real-time)
- NSM: [current value + 7-day trend]
- Error rate / uptime
- Active users today vs same day last week

## Tier 2: Review Weekly
- AARRR funnel with week-over-week change
- Top 3 metric tree levers with trends
- Recent launch/experiment metrics
- Counter-metrics (to catch regressions)

## Tier 3: Review Monthly
- Cohort retention curves (latest 6 cohorts)
- Revenue breakdown (new, expansion, contraction, churn)
- NPS/CSAT trend
- Segmented metrics (by channel, size, geography)
```

### Key Stats Reminders
- **P < 0.05** = significant. **Correlation ≠ Causation** — use A/B tests to prove. **Sample size matters** — see pm-experimentation.

## Common Mistakes

1. **Analysis without a question** — "Let me look at the data" produces nothing. Start with a specific question: "Why did D7 retention drop 5 points last month?"
2. **Averages hide everything** — An average retention of 30% could mean 60% for one segment and 10% for another. Always segment.
3. **Ignoring statistical significance** — A 2% lift on 100 users is noise. Check sample size and confidence intervals before acting.
4. **Confusing correlation with causation** — Power users use more features AND retain better. That doesn't mean forcing features on casual users improves retention.
5. **Not tracking baselines** — You can't set a target or measure improvement without knowing where you started.
6. **Dashboard as decoration** — If the dashboard doesn't trigger actions, it's not useful. Every metric should have an owner and an action threshold.
