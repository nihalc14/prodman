---
name: pm-market-sizing
description: "Size markets using TAM/SAM/SOM, Revenue Ceiling, and the 5-Animal Model. Bottom-up sizing grounded in confirmed demand, not top-down fantasies."
user-invocable: true
argument-hint: "[product or market to size]"
---

# Market Sizing

Help the user estimate market size accurately using bottom-up methods grounded in confirmed demand.

## When to Use

- Evaluating whether a market opportunity is large enough to pursue
- Building the market section of a pitch deck or business case
- Assessing revenue ceiling for strategic planning
- Deciding which segment to expand into next
- Sanity-checking top-down TAM claims from investors or analysts

## Step 1: Understand TAM/SAM/SOM

```
TAM (Total Addressable Market)
└── Everyone who could theoretically buy your product
    Example: All businesses that manage projects

SAM (Serviceable Addressable Market)
└── TAM filtered by your reach: geography, language, channel, segment
    Example: English-speaking SMBs in North America that use SaaS tools

SOM (Serviceable Obtainable Market)
└── SAM filtered by realistic capture: competition, sales capacity, awareness
    Example: SMBs we can realistically acquire in the next 12-18 months
```

**Critical rule:** Investors expect TAM. Operators need SOM. Strategy uses SAM. Build your plans on SOM, not TAM fantasies.

## Step 2: Use the Revenue Ceiling Formula

The most practical sizing method for product decisions:

```
Revenue Ceiling = ARPU x N x P
```

| Variable | Definition | How to Estimate |
|----------|-----------|-----------------|
| **ARPU** | Average Revenue Per User (annual) | Current revenue/user, or WTP survey if pre-revenue |
| **N** | Number of customers in confirmed target market | Bottom-up count of your specific segment |
| **P** | Realistic % of market you can capture | Based on competitive landscape (typically 5-20%) |

### Worked Example: B2B Analytics SaaS
```
ARPU: $2,400/year ($200/month)
N: 45,000 mid-market SaaS companies in North America
P: 8% (2 strong competitors + long tail)

Revenue Ceiling = $2,400 x 45,000 x 0.08 = $8.6M ARR
```

**Is $8.6M enough?** Depends on your goals. If you need $100M ARR, you need to expand segments or increase ARPU.

### Key Rules
- Use the problem your product CURRENTLY solves, not adjacent markets
- Don't add potential markets where you haven't validated PMF
- Confirmed market (current PMF segment) ≠ Potential market (future expansion)
- Bottom-up > Top-down. Always.

## Step 3: Apply the 5-Animal Model (Christoph Janz)

What class of business are you building to reach $100M ARR?

| Animal | ARPU/Year | Customers Needed | Sales Model |
|--------|----------|-----------------|-------------|
| Flies | $0.10 | 1,000,000,000 | Consumer, ad-supported |
| Mice | $10 | 10,000,000 | Self-serve, freemium |
| Rabbits | $1,000 | 100,000 | Self-serve + light sales |
| Deer | $10,000 | 10,000 | Inside sales |
| Elephants | $100,000 | 1,000 | Enterprise field sales |

### Diagnostic Questions
```
Your current ARPU: $[X]/year
You are a: [Animal type]
To reach $100M ARR, you need: [N] customers
Your confirmed market has: [M] potential customers
Gap: [N - M] customers

If N > M, you have three options:
1. Expand to adjacent segments (increase M)
2. Increase ARPU (move up to the next animal)
3. Accept a smaller business
```

### Worked Example
```
ARPU: $500/year → "Rabbit" ($1,000 tier, so between Mouse and Rabbit)
Need: 200,000 customers for $100M
Confirmed market: 50,000 companies

Options:
1. Expand from "marketing teams" to "all teams" → 200,000+ companies
2. Add premium tier at $2,000/year → need only 50,000 customers
3. Both: expand segment AND increase ARPU
```

## Step 4: Bottom-Up Sizing Method

### Process
1. **Define the problem** — What specific problem does your product solve?
2. **Identify who has it** — List the characteristics of people/companies with this problem
3. **Count them** — Use data sources to estimate the population
4. **Apply filters** — Geography, language, tech adoption, company size
5. **Estimate WTP** — What portion would pay, and how much?
6. **Calculate** — Population x Filter % x WTP x ARPU

### Data Sources for Counting
| Source | What You Learn |
|--------|---------------|
| Census / government data | Industry sizes, employment, demographics |
| Industry reports (Gartner, Forrester) | Market size, growth rates |
| LinkedIn Sales Navigator | Company count by industry, size, geography |
| Job postings (Indeed, LinkedIn) | Companies actively hiring for relevant roles |
| Stack Overflow / BuiltWith | Technology adoption rates |
| App stores | Category download volumes |
| Competitor revenue (if public) | Validated market size |

### Top-Down vs Bottom-Up Comparison
```
TOP-DOWN (sanity check only):
"The global project management software market is $7.5B.
We'll capture 1%." → $75M
Problems: Assumes everything is addressable. 1% is arbitrary.

BOTTOM-UP (use for decisions):
"There are 150,000 software companies in NA with 50-500 employees.
60% use project management tools. 30% are unhappy with current solution.
Our WTP survey shows $200/month. Realistic capture: 5%."
→ 150,000 x 0.6 x 0.3 x $2,400 x 0.05 = $3.24M ARR (Year 1 SOM)
```

## Step 5: Market Expansion Analysis

### When Current Market Isn't Enough
```
## Expansion Options

| Direction | New Segment | Estimated N | ARPU Impact | Effort |
|-----------|------------|-------------|-------------|--------|
| Adjacent segment | [Segment] | [+N customers] | [Same/Higher/Lower] | [H/M/L] |
| New geography | [Region] | [+N customers] | [Adjusted for region] | [H/M/L] |
| Move up-market | [Enterprise] | [+N customers] | [Higher ARPU] | [High] |
| Move down-market | [SMB/Consumer] | [+N customers] | [Lower ARPU] | [Medium] |
| New use case | [JTBD] | [+N customers] | [Same] | [Medium] |

Priority: [Which expansion path has best N x ARPU / Effort?]
```

## Which Framework to Choose

| Situation | Framework | Output |
|-----------|-----------|--------|
| Pitch deck / investor meeting | TAM/SAM/SOM + Revenue Ceiling | Market size story |
| Strategic planning | Revenue Ceiling + 5-Animal Model | Growth constraints + options |
| New market evaluation | Bottom-up sizing + 5 Forces | Go/no-go decision |
| Expansion planning | Market expansion analysis | Prioritized expansion paths |
| Quick sanity check | 5-Animal Model | Business class + customer target |

## Common Mistakes

1. **Top-down fantasy** — "The market is $50B, we just need 0.1%" is not a plan. It's a wish. Use bottom-up.
2. **Counting the wrong N** — Your N is people/companies with the specific problem you solve, not everyone in the industry.
3. **Confusing TAM with SOM** — TAM is theoretical ceiling. SOM is what you can actually capture in 12-18 months. Plan on SOM.
4. **Ignoring competition in P** — A market with 3 strong incumbents has a very different P than a greenfield market.
5. **Static sizing** — Markets grow and shrink. Estimate current size AND growth rate. A $10M market growing 40%/year is more attractive than a $50M market growing 3%.
6. **Adjacent market inflation** — Don't add adjacent markets where you haven't validated demand. "We could also do X" doesn't make X part of your current market.
