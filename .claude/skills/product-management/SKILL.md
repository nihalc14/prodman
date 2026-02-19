---
name: product-management
description: "Master PM skill router: 18 product management frameworks across Discovery, Strategy, Build, and Growth. Routes to the right sub-skill based on your question."
user-invocable: true
argument-hint: "[your PM question or topic]"
---

# Product Management Skills Router

You have access to 18 specialized PM sub-skills organized across 4 domains. Your job is to detect what the user needs and load the right sub-skill.

## Routing Table

### DISCOVER Domain
| Skill | Trigger Keywords | Path |
|-------|-----------------|------|
| pm-user-interviewing | interview, user research, mom test, feedback, survey, PMF survey, talk to users | pm-user-interviewing |
| pm-jobs-to-be-done | JTBD, jobs to be done, forces of progress, switch interview, customer motivation, hiring criteria | pm-jobs-to-be-done |
| pm-competitive-intelligence | competitor, competitive, moat, 7 powers, market map, win/loss, battlecard | pm-competitive-intelligence |
| pm-market-sizing | TAM, SAM, SOM, market size, revenue ceiling, addressable market, 5-animal model | pm-market-sizing |
| pm-design-thinking | design thinking, double diamond, empathy map, journey map, HMW, design sprint | pm-design-thinking |

### STRATEGIZE Domain
| Skill | Trigger Keywords | Path |
|-------|-----------------|------|
| pm-product-strategy | strategy, vision, playing to win, strategy kernel, LNO, 6Q framework, where to play | pm-product-strategy |
| pm-product-positioning | positioning, April Dunford, category, differentiation, competitive alternative, narrative | pm-product-positioning |
| pm-okrs-and-goals | OKR, objective, key result, goal setting, cascading, alignment, north star | pm-okrs-and-goals |
| pm-pricing | pricing, monetization, Van Westendorp, WTP, willingness to pay, freemium, packaging, tiers | pm-pricing |

### BUILD Domain
| Skill | Trigger Keywords | Path |
|-------|-----------------|------|
| pm-prioritization | prioritize, RICE, Kano, backlog, value effort, what to build, shape up, appetite | pm-prioritization |
| pm-decision-making | decision, one-way door, two-way door, SPADE, 5 whys, RAPID, disagree and commit | pm-decision-making |
| pm-stakeholder-management | stakeholder, RACI, managing up, executive, Minto, communication, alignment, buy-in | pm-stakeholder-management |
| pm-roadmap-communication | roadmap, now next later, saying no, feature request, roadmap review, WIP limit | pm-roadmap-communication |

### GROW Domain
| Skill | Trigger Keywords | Path |
|-------|-----------------|------|
| pm-product-launch | launch, go to market, GTM, beta, rollout, launch plan, announcement | pm-product-launch |
| pm-metrics-frameworks | metric, north star, AARRR, pirate metrics, metric tree, GLD, counter-metric, KPI | pm-metrics-frameworks |
| pm-experimentation | A/B test, experiment, hypothesis, sample size, statistical significance, feature flag | pm-experimentation |
| pm-growth-and-plg | growth, PLG, product-led, activation, retention, habit, hook model, viral, flywheel, B=MAT | pm-growth-and-plg |
| pm-data-analysis | cohort, funnel, retention curve, data analysis, SQL, dashboard, segmentation analysis | pm-data-analysis |

## Detection Logic

Apply this 3-tier detection:

### Tier 1: Direct Keyword Match
Scan the user's message for trigger keywords above. If a clear match exists, load that sub-skill immediately.

### Tier 2: Domain Match
If no direct keyword match but the topic clearly falls within one domain, present 2-3 most relevant sub-skills from that domain and ask which to use.

### Tier 3: Clarifying Question
If the topic is ambiguous or spans multiple domains, ask: "I can help with that. Which of these angles would be most useful?" and list the 2-3 most likely sub-skills with one-line descriptions.

## Execution

Once you identify the right sub-skill, use the Read tool to load its SKILL.md:
```
.claude/skills/[skill-name]/SKILL.md
```

Then follow that sub-skill's instructions to help the user.

## Quick Reference

If the user asks "what can you help with?" or wants an overview, present this:

**DISCOVER:** User Interviewing | JTBD | Competitive Intelligence | Market Sizing | Design Thinking
**STRATEGIZE:** Product Strategy | Positioning | OKRs & Goals | Pricing
**BUILD:** Prioritization | Decision Making | Stakeholder Management | Roadmap Communication
**GROW:** Product Launch | Metrics Frameworks | Experimentation | Growth & PLG | Data Analysis
