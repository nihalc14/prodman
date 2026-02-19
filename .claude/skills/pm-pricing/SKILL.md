---
name: pm-pricing
description: "Set product pricing using Van Westendorp, willingness-to-pay research, PLG pricing models, and Good/Better/Best packaging. From WTP to tier configuration."
user-invocable: true
argument-hint: "[product to price or pricing challenge]"
---

# Pricing & Monetization

Help the user research willingness-to-pay, design pricing tiers, and choose the right monetization strategy.

## When to Use

- Setting pricing for a new product or feature
- Redesigning pricing tiers or packaging
- Evaluating freemium vs free trial vs paid-only
- Preparing for a price increase
- Assessing whether you're leaving money on the table

## Step 1: Research Willingness to Pay (Van Westendorp)

### The 4 Questions
Ask your target audience:

```
1. At what price would you consider [product] so inexpensive that
   you'd question its quality? (Too Cheap)

2. At what price would you consider [product] a bargain — a great
   buy for the money? (Cheap / Good Value)

3. At what price would [product] start to seem expensive — you'd
   have to think carefully before buying? (Expensive)

4. At what price would [product] be so expensive that you wouldn't
   consider buying it? (Too Expensive)
```

### How to Analyze
Plot four cumulative distribution curves. Key intersections:

```
Point of Marginal Cheapness (PMC): Too Cheap = Expensive curves cross
Point of Marginal Expensiveness (PME): Too Expensive = Cheap curves cross
Optimal Price Point (OPP): Too Cheap = Too Expensive curves cross
Indifference Price Point (IDP): Cheap = Expensive curves cross

Acceptable price range: PMC to PME
Optimal price: between OPP and IDP
```

**Sample size:** Minimum 50-100 respondents from your target segment. More for higher confidence.

## Step 2: Rank Feature Value (MaxDiff Survey)

Determine which features drive the most perceived value:

### How It Works
Present sets of 4-5 features. For each set, ask:
- "Which is MOST valuable to you?"
- "Which is LEAST valuable to you?"

Repeat with different feature combinations (8-12 rounds).

### Output
Ranked list of features by perceived value, used to assign features to tiers.

```
## Feature Value Ranking

| Rank | Feature | Utility Score | Tier Assignment |
|------|---------|--------------|-----------------|
| 1 | [Most valued] | [Score] | All tiers |
| 2 | [High value] | [Score] | All tiers |
| 3 | [Medium-high] | [Score] | Pro + Enterprise |
| 4 | [Medium] | [Score] | Pro + Enterprise |
| 5 | [Lower] | [Score] | Enterprise only |
| ... | ... | ... | ... |
```

## Step 3: Design Tiers with Leaders/Fillers/Killers

### Framework
```
LEADERS — What people actually want to buy (core of the bundle)
FILLERS — Would buy in bundle, not standalone (complement the leader)
KILLERS — Kill the bundle by depreciating perceived value (exclude or add-on)
```

### Tier Design Template
```
## Free / Starter
- Core feature (limited): [Leader, capped version]
- [Filler feature 1]
- Purpose: Acquire users, demonstrate value

## Pro ($X/month)
- Core feature (full): [Leader, uncapped]
- [Filler feature 2]
- [Filler feature 3]
- Purpose: Primary revenue tier, most users land here

## Enterprise ($X/month)
- Everything in Pro
- [High-value feature]: [Leader for enterprise segment]
- [Admin/security features]: [Fillers for enterprise buyers]
- Purpose: Large accounts, higher ARPU
```

### Good/Better/Best Rules
1. Free tier should demonstrate value but create natural upgrade pressure
2. Middle tier should be the "obvious" choice (most features per dollar)
3. Top tier handles objections from large buyers (security, compliance, SLA)
4. Each tier should have a clear "reason to upgrade" from the one below

## Step 4: Choose Pricing Model

| Model | Best For | Examples | Pros | Cons |
|-------|---------|---------|------|------|
| **Flat rate** | Simple products | Basecamp | Simple to understand | Leaves money on table |
| **Per seat** | Collaboration tools | Slack, Notion | Scales with value | Discourages adoption |
| **Usage-based** | Infrastructure, API | AWS, Twilio | Aligns with value | Unpredictable bills |
| **Tiered** | Most SaaS | Most B2B SaaS | Clear upgrade path | Tier boundaries feel arbitrary |
| **Freemium** | High-volume, low WTP | Spotify, Dropbox | Large funnel | Low conversion (2-5%) |
| **Free trial** | High WTP, complex product | Salesforce | Higher conversion (15-25%) | No ongoing free exposure |
| **Reverse trial** | Best of both | Airtable, Loom | Try premium, keep free | Complex to implement |

### PLG Pricing Decision Tree
```
Can users get value without paying?
├── Yes → Is your product viral (users invite others)?
│   ├── Yes → Freemium (maximize top of funnel)
│   └── No → Free trial with time limit (14-30 days)
└── No → Direct paid / sales-led
```

## Step 5: Choose Pricing Strategy

| Strategy | When to Use | Example |
|----------|------------|---------|
| **Penetration** | New market, need share fast | Low price → raise after market capture |
| **Skimming** | Innovation, early adopters pay premium | Launch high → reduce over time |
| **Value-based** | Clear differentiation, measurable ROI | Price based on customer value delivered |
| **Competitive** | Crowded market, similar products | Match or undercut competitors |

### Pricing Psychology
- **Anchoring**: Show the expensive tier first — makes the middle tier feel reasonable
- **Decoy effect**: Add an option that makes your target tier look better by comparison
- **Annual discount**: Offer 15-20% off for annual billing — improves cash flow and retention
- **Price ending**: $49/month feels meaningfully cheaper than $50/month (left-digit effect)

## Step 6: Execute Price Changes

### Price Increase Playbook
```
1. Add value first — launch new features or tier improvements
2. Communicate 30-60 days in advance
3. Grandfather existing customers (optional, time-limited)
4. Frame as investment: "To continue building [value], we're updating pricing"
5. Offer annual option at current monthly rate
6. Monitor churn for 90 days post-change
```

### Key Pricing Metrics
```
- ARPU (Average Revenue Per User): Total revenue / Active users
- LTV (Lifetime Value): ARPU / Monthly churn rate
- LTV:CAC ratio: Target > 3:1
- Expansion revenue: Revenue growth from existing customers
- Net Revenue Retention (NRR): Target > 100% (means expansion > churn)
- Price elasticity: % change in demand / % change in price
```

## Which Framework to Choose

| Situation | Start With | Then |
|-----------|-----------|------|
| New product, no pricing yet | Van Westendorp → MaxDiff → Tier design | Launch at OPP |
| Existing product, underpriced | Van Westendorp (re-run) → Price increase playbook | Communicate and monitor |
| Too many features, unclear tiers | Leaders/Fillers/Killers analysis | Redesign tiers |
| Low conversion from free | Free vs freemium vs trial analysis | PLG decision tree |
| Enterprise expansion | Add enterprise tier with security/admin features | Per-seat or usage pricing |

## Common Mistakes

1. **Underpricing** — Most products are underpriced. Underpricing signals low value and leaves money on the table. Test higher prices.
2. **Cost-plus pricing** — Pricing based on cost + margin ignores customer value. A feature that saves a customer $10K/month is worth more than your $50/month cost to serve.
3. **Too many tiers** — More than 3-4 tiers creates decision paralysis. Good/Better/Best is sufficient for most products.
4. **Free tier too generous** — If 95% of users never upgrade, your free tier delivers too much value. Tighten the cap.
5. **No pricing research** — Setting prices in a conference room without talking to customers is guessing. Run Van Westendorp at minimum.
6. **Price changes without communication** — Surprising customers with price changes destroys trust. Communicate early, add value, grandfather.
