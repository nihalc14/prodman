# Product Management Skills — 18 AI Agent Skills

**18 battle-tested product management frameworks, packaged as AI agent skills.** Each skill transforms a proven PM framework into a structured, template-rich guide that any AI coding agent (Claude Code, Cursor, Windsurf, and others) can use to help you with real product management work.

Whether you're a PM preparing for a product review, a founder sizing your market, or an engineer who just got asked to "think more like a PM" — these skills give you expert-level frameworks on demand.

## GitHub Repository

https://github.com/akhil08agrawal/product-management-skills

## How It Works

The collection includes a **master router** (`/product-management`) that detects your question and loads the right sub-skill automatically. Or invoke any of the 18 skills directly by name.

**Every skill includes:**
- When to Use — situations where this framework applies
- Step-by-step process with templates and placeholder markers
- Frameworks with worked examples using real numbers
- Decision guidance for picking the right approach
- Common mistakes and anti-patterns to avoid

## Quick Start

**1. Clone the repo:**
```bash
git clone https://github.com/akhil08agrawal/product-management-skills.git
```

**2. Copy skills into your project:**
```bash
cp -r product-management-skills/.claude/skills/* your-project/.claude/skills/
```

**3. Use them:**
```
/product-management how do I prioritize my backlog?
```

Or invoke any sub-skill directly: `/pm-prioritization`, `/pm-growth-and-plg`, etc.

---

# Skill Map

The 18 skills are organized across 4 domains that mirror the product lifecycle:

| | DISCOVER | STRATEGIZE | BUILD | GROW |
|--|----------|-----------|-------|------|
| 1 | User Interviewing | Product Strategy | Prioritization | Product Launch |
| 2 | Jobs-to-be-Done | Product Positioning | Decision Making | Metrics Frameworks |
| 3 | Competitive Intelligence | OKRs & Goals | Stakeholder Management | Experimentation |
| 4 | Market Sizing | Pricing | Roadmap Communication | Growth & PLG |
| 5 | Design Thinking | | | Data Analysis |

---

# DISCOVER — Understand Your Users and Market

The Discover domain helps you build conviction about what to build by deeply understanding users, their jobs, the competitive landscape, market opportunity, and the problem space.

## 1. User Interviewing

**Run effective user interviews using Mom Test, Five Questions, and Superhuman PMF Survey.**

Helps you plan, conduct, and synthesize user interviews that uncover real needs instead of collecting polite lies.

**When to use:** Exploring a new problem space before building. Validating whether a pain point is real. Measuring product-market fit. Understanding churn or activation failures. Informing positioning or pricing decisions.

**Key frameworks:**
- **GAPS Framework** — Structure research goals using Goal, Approach, Preparation, Synthesis
- **The Mom Test** (Rob Fitzpatrick) — Ask about their life, not your idea. Ask about past behavior, not future opinions. Talk less, listen more.
- **Superhuman PMF Survey** (Sean Ellis) — "How would you feel if you could no longer use this product?" 40%+ "very disappointed" = strong PMF signal
- **Atomic Research Method** — Break interviews into nuggets, tag, cluster into themes, prioritize by frequency x severity

**Templates included:** Mom Test question template, bad-vs-good question comparison, PMF survey structure, research summary output template, bias mitigation table.

---

## 2. Jobs-to-be-Done (JTBD)

**Understand why customers hire products using JTBD interviews, Forces of Progress, and outcome-driven innovation.**

Identifies the "job" customers hire a product to do, then uses that insight for innovation and positioning.

**When to use:** Defining product vision. Understanding why customers switch. Finding underserved market opportunities. Improving positioning. Segmenting users by job rather than demographics.

**Key frameworks:**
- **JTBD Formula** — Job = Mindset(Context) -> Functional Outcome -> Emotional Outcome
- **Forces of Progress** — Push of current situation + Pull of new solution vs. Anxiety of new solution + Habit of the present. For switching to happen: Push + Pull > Anxiety + Habit
- **Switch Interviews** — Interview 8-10 recent switchers to map the decision timeline
- **Outcome-Driven Innovation (ODI)** — Plot desired outcomes on Importance vs Satisfaction matrix to find underserved opportunities

**Templates included:** Forces mapping template, switch interview question set (8 questions), job statement format, competing solutions analysis table.

---

## 3. Competitive Intelligence

**Analyze competitive landscape using market mapping, win/loss analysis, and Hamilton's 7 Powers.**

Build sustainable moats and respond to competitive threats with structured intelligence gathering.

**When to use:** Entering a new market. Responding to a competitive threat. Building investor materials. Identifying sustainable advantages. Understanding win/loss patterns.

**Key frameworks:**
- **Market Mapping** — Map competitors on two strategic dimensions to find whitespace
- **Win/Loss Analysis** — Structured post-deal interviews to understand why you win and lose deals
- **Hamilton's 7 Powers** — Scale economies, network effects, counter-positioning, switching costs, branding, cornered resource, process power
- **Porter's Five Forces** — Supplier power, buyer power, substitution threat, new entrant threat, competitive rivalry

**Templates included:** Competitive profile template, market map matrix, win/loss interview guide, 7 Powers assessment scorecard, battlecard template.

---

## 4. Market Sizing

**Size markets using TAM/SAM/SOM, Revenue Ceiling, and the 5-Animal Model.**

Bottom-up sizing grounded in confirmed demand, not top-down fantasies.

**When to use:** Evaluating a new product or market opportunity. Building financial models or investor decks. Deciding between market entry options. Setting realistic revenue targets.

**Key frameworks:**
- **TAM/SAM/SOM** — Total Addressable Market (everyone who could buy), Serviceable Addressable Market (your segment), Serviceable Obtainable Market (realistic near-term capture)
- **Bottom-Up vs. Top-Down** — Always prefer bottom-up: count customers x willingness to pay. Top-down ("1% of a $10B market") is a red flag.
- **Revenue Ceiling** — Maximum revenue = reachable customers x conversion rate x average revenue per customer x retention
- **5-Animal Model** — Mice (<$100 ACV), Rabbits ($100-$1K), Deer ($1K-$10K), Elephants ($10K-$100K), Whales (>$100K) — each requires different go-to-market

**Templates included:** TAM/SAM/SOM calculation worksheet, revenue ceiling model, bottom-up sizing template, 5-animal classification guide.

---

## 5. Design Thinking

**Apply design thinking: Double Diamond, empathy maps, journey maps, How Might We questions, and design sprints.**

Solve the right problems by deeply understanding user needs before jumping to solutions.

**When to use:** Starting a new product initiative. Redesigning an existing experience. Stuck on what to build next. Running a team workshop or sprint. Reframing a problem that hasn't yielded good solutions.

**Key frameworks:**
- **Double Diamond** — Diverge (discover) -> Converge (define) -> Diverge (develop) -> Converge (deliver)
- **Empathy Maps** — What users say, think, feel, and do — reveals gaps between stated and actual behavior
- **Customer Journey Maps** — Map every touchpoint across stages: awareness, consideration, purchase, use, advocacy
- **How Might We (HMW)** — Transform problem statements into opportunity questions: "How might we [desired outcome] for [user] when [context]?"
- **Design Sprints** — 5-day structured process: Map, Sketch, Decide, Prototype, Test

**Templates included:** Empathy map canvas, journey map template, HMW question generator, design sprint day-by-day guide.

---

# STRATEGIZE — Define Where to Play and How to Win

The Strategize domain helps you make coherent strategic choices about direction, positioning, goals, and pricing.

## 6. Product Strategy

**Build product strategy using Strategy Kernel, Playing to Win, LNO Framework, and the 6Q Framework.**

Move from vision to coherent, defensible strategic choices.

**When to use:** Setting product direction for the next 1-3 years. Deciding which markets or segments to pursue. Aligning the team on strategic priorities. Evaluating whether current strategy is working.

**Key frameworks:**
- **Strategy Kernel** (Richard Rumelt) — Diagnosis (what's going on?) -> Guiding Policy (approach to the challenge) -> Coherent Actions (coordinated steps)
- **Playing to Win** (Lafley & Martin) — 5 choices: Winning aspiration, Where to play, How to win, Capabilities, Management systems
- **LNO Framework** — Categorize work as Leverage (10x impact), Neutral (expected impact), or Overhead (necessary but low impact). Spend 80% of creative energy on L tasks.
- **6Q Framework** — Six questions every product strategy must answer: Why now? Who specifically? What job? Why us? What's the wedge? How does this compound?

**Templates included:** Strategy kernel template, Playing to Win cascade, LNO categorization worksheet, 6Q strategy brief.

---

## 7. Product Positioning

**Position products using April Dunford's Obviously Awesome framework.**

Define your competitive alternatives, unique attributes, value, target market, and market category.

**When to use:** Launching a new product or feature. Repositioning after market changes. Messaging isn't resonating with buyers. Sales team struggles to differentiate. Entering a new market segment.

**Key frameworks:**
- **Obviously Awesome** (April Dunford) — 5 components: Competitive alternatives, Unique attributes, Value (for customers), Target customers (who cares most), Market category (context for value)
- **Counter-Positioning** — Position against what the dominant player CAN'T do, not what they don't do
- **5 Rules of Positioning** — Market category is the context that makes your value obvious. Choose deliberately.

**Templates included:** 5-component positioning canvas, competitive alternatives worksheet, positioning statement template, counter-positioning analysis.

---

## 8. OKRs & Goals

**Write and cascade OKRs that connect product strategy to measurable outcomes.**

Avoid common anti-patterns and align teams from vision to execution.

**When to use:** Quarterly or annual planning. Translating strategy into measurable goals. Aligning multiple teams. Reviewing goal progress. Replacing vague goals with outcome-based targets.

**Key frameworks:**
- **OKR Anatomy** — Objective (qualitative, inspiring, time-bound) + Key Results (quantitative, measurable, outcome-based). 3-5 KRs per objective.
- **Cascading OKRs** — Company -> Department -> Team. Each level's KRs become input to the next level's Objectives.
- **Grading Scale** — 0.0-1.0 scale. Sweet spot is 0.6-0.7 (stretch goals that are ambitious but achievable). 1.0 = not ambitious enough. <0.4 = unrealistic.
- **Anti-Patterns** — Output-based KRs ("ship feature X"), too many objectives, sandbagging, setting and forgetting

**Templates included:** OKR writing template, cascading alignment worksheet, quarterly OKR review template, anti-pattern checklist.

---

## 9. Pricing

**Set product pricing using Van Westendorp, willingness-to-pay research, and Good/Better/Best packaging.**

From WTP research to tier configuration.

**When to use:** Setting initial pricing. Evaluating a price change. Designing pricing tiers. Moving from free to paid. Analyzing willingness to pay.

**Key frameworks:**
- **Van Westendorp Price Sensitivity Meter** — 4 questions that reveal acceptable price range, optimal price point, and point of marginal cheapness/expensiveness
- **MaxDiff Analysis** — Force-rank feature importance to identify which features belong in which tier
- **Leaders/Fillers/Killers** — Leader features (drive upgrades), Filler features (pad perceived value), Killer features (justify premium tier)
- **PLG Pricing Models** — Free trial vs freemium vs reverse trial. Choose based on time-to-value and product complexity.

**Templates included:** Van Westendorp survey template, Good/Better/Best tier design worksheet, pricing decision tree, PLG pricing model comparison.

---

# BUILD — Prioritize, Decide, and Communicate

The Build domain helps you decide what to build, make good decisions, manage stakeholders, and communicate your roadmap.

## 10. Prioritization

**Prioritize product work using RICE, Kano, Value/Effort, and Shape Up appetite.**

Make defensible decisions about what to build next.

**When to use:** Backlog grooming. Sprint or cycle planning. Deciding between competing feature requests. Justifying roadmap decisions to stakeholders. Balancing tech debt vs. new features.

**Key frameworks:**
- **RICE Scoring** — Reach x Impact x Confidence / Effort. Normalizes comparison across very different initiatives.
- **Kano Model** — Categorize features as Must-haves (expected), Performance (more is better), or Delighters (unexpected joy). Invest in delighters for differentiation.
- **Value/Effort Matrix** — 2x2 plot: Quick wins (high value, low effort), Big bets (high value, high effort), Fill-ins (low value, low effort), Money pit (low value, high effort)
- **Shape Up Appetite** (Ryan Singer) — Set a time budget (appetite) FIRST, then design a solution that fits. "How much is this problem worth?" not "How long will this take?"
- **ReCURS Framework** — Reach, Confidence, Urgency, Revenue, Strategic alignment — a weighted prioritization model

**Templates included:** RICE scoring spreadsheet template, Kano survey question format, value/effort matrix, appetite-setting worksheet.

---

## 11. Decision Making

**Make better product decisions using One-Way/Two-Way Doors, SPADE, 5 Whys, and RAPID.**

Match decision rigor to decision reversibility.

**When to use:** Deciding on architecture, pricing, or market entry (high-stakes decisions). Resolving team disagreements. Investigating root causes. Establishing decision-making processes.

**Key frameworks:**
- **One-Way/Two-Way Doors** (Bezos) — Two-way door decisions (reversible) should be made quickly by individuals. One-way door decisions (irreversible) deserve thorough analysis.
- **SPADE** — Setting, People, Alternatives, Decide, Explain. A structured framework for high-stakes decisions.
- **5 Whys** — Ask "why" iteratively to get from symptoms to root causes. Stop when you reach a systemic/process issue.
- **RAPID** — Recommend, Agree, Perform, Input, Decide. Clarifies who has which role in a decision.

**Templates included:** SPADE decision doc template, 5 Whys worksheet, RAPID role assignment matrix, decision log template.

---

## 12. Stakeholder Management

**Manage stakeholders using RACI, Minto Pyramid, and Reverse-Z review process.**

Communicate decisions, manage up, and build alignment across functions.

**When to use:** Launching cross-functional initiatives. Managing executive expectations. Presenting decisions or proposals. Navigating organizational politics. Building buy-in for strategic changes.

**Key frameworks:**
- **RACI Matrix** — Responsible, Accountable, Consulted, Informed. Clarifies who does what for every deliverable.
- **Minto Pyramid** (Barbara Minto) — Start with the answer, then provide supporting arguments, then evidence. Executives want bottom-line-up-front.
- **Reverse-Z Review Process** — Present to junior stakeholders first, incorporate feedback, then move up. Never surprise senior leaders.
- **Managing Up / CLT** — Clarity (what's the ask?), Logic (why this approach?), Timeline (when will it happen?)

**Templates included:** RACI matrix template, Minto-style executive summary format, stakeholder map template, managing up checklist.

---

## 13. Roadmap Communication

**Build and communicate roadmaps using Now/Next/Later, audience-specific formats, and techniques for saying no.**

**When to use:** Quarterly roadmap planning. Stakeholder or board presentations. Responding to feature requests. Aligning engineering and business teams. Setting expectations with customers.

**Key frameworks:**
- **Now/Next/Later** — Time-horizon based roadmap. Now (committed, detailed), Next (planned, less detailed), Later (exploring, high-level). Avoids false precision of date-based roadmaps.
- **Audience-Specific Formats** — Engineers need scope and dependencies. Executives need outcomes and bets. Customers need value and timing windows.
- **Saying No Gracefully** — Acknowledge the request, explain the trade-off, offer alternatives. "Yes, and" or "Not now, because" — never just "No."
- **WIP Limits** — Limit work-in-progress to improve flow and reduce context-switching. Fewer things in flight = faster delivery.

**Templates included:** Now/Next/Later roadmap template, audience-specific presentation formats, feature request response templates, roadmap review agenda.

---

# GROW — Launch, Measure, Experiment, and Scale

The Grow domain helps you launch products, define metrics, run experiments, drive growth, and analyze data.

## 14. Product Launch

**Plan and execute product launches using launch tiers, beta strategies, and cross-functional playbooks.**

From MVP validation to coordinated rollout.

**When to use:** Launching a new product or major feature. Planning a beta program. Coordinating cross-functional launch activities. Deciding on launch strategy (big bang vs. gradual rollout).

**Key frameworks:**
- **Launch Tiers** — Tier 1 (company-wide, coordinated marketing), Tier 2 (department-level, targeted comms), Tier 3 (team-level, quiet ship). Match launch effort to impact.
- **MVP Validation** — Define success criteria BEFORE launch. What signal would make you invest more? What would make you kill it?
- **Beta Strategy** — Closed beta (handpicked users, qualitative feedback) vs. Open beta (broader, quantitative signals). Choose based on product maturity.
- **Launch Playbook** — Cross-functional checklist: engineering readiness, marketing assets, sales enablement, support documentation, success metrics.

**Templates included:** Launch tier decision matrix, beta program design template, cross-functional launch playbook, post-launch review template.

---

## 15. Metrics Frameworks

**Define and structure product metrics using North Star, AARRR, metric trees, and Growth Levers Diagrams.**

Measure what matters and avoid vanity metrics.

**When to use:** Defining product KPIs. Building metric hierarchies. Diagnosing metric movements. Aligning teams on success measures. Reviewing product health.

**Key frameworks:**
- **North Star Metric** — The single metric that best captures the value you deliver to customers. Must be measurable, actionable, and connected to revenue.
- **AARRR (Pirate Metrics)** — Acquisition, Activation, Retention, Revenue, Referral. A funnel for measuring the full user lifecycle.
- **Metric Trees** — Decompose high-level metrics into actionable levers. Revenue = Users x Conversion x ARPU. Each branch reveals where to intervene.
- **Growth Levers Diagram (GLD)** — Visual map of all levers that drive your North Star, with current values and improvement opportunities.
- **Counter-Metrics** — Every metric needs a counter-metric to prevent gaming. Signup rate needs quality/retention counter. Revenue needs churn counter.

**Templates included:** North Star metric definition worksheet, AARRR funnel template, metric tree builder, GLD canvas, counter-metric pairing guide.

---

## 16. Experimentation

**Design and run A/B tests: hypothesis design, sample sizing, statistical significance, and common pitfalls.**

De-risk product decisions with data.

**When to use:** Validating a product change before full rollout. Comparing two design approaches. Quantifying the impact of a change. Building a culture of evidence-based decisions.

**Key frameworks:**
- **Hypothesis Design** — If [change], then [metric] will [direction] by [amount], because [reasoning]. Strong hypotheses are specific, measurable, and have a causal mechanism.
- **Sample Size Calculation** — Based on baseline rate, minimum detectable effect, significance level, and statistical power. Quick reference tables included.
- **Pre-Launch Checklist** — 8-point checklist covering hypothesis, sample size, duration, metrics, randomization, conflicts, tracking, and rollback.
- **Decision Framework** — Structured tree: significant + positive -> check guardrails -> ship or iterate. Not significant -> investigate power or accept null result.
- **Guardrail Metrics** — Metrics that should NOT degrade. If primary metric improves but guardrails break, don't ship.

**Templates included:** Hypothesis template, sample size quick reference table, pre-launch checklist, experiment report template, decision tree.

---

## 17. Growth & PLG

**Build product-led growth engines using B=MAT, habit loops, PLG flywheel, retention curves, and engagement strategies.**

From activation to expansion revenue.

**When to use:** Designing or optimizing activation flow. Improving retention. Building habit-forming product loops. Transitioning from sales-led to product-led growth. Diagnosing stalled growth.

**Key frameworks:**
- **B=MAT** (Fogg) — Behavior = Motivation x Ability x Trigger. Every user action requires all three. If any component is zero, the behavior doesn't happen.
- **Activation Flow** — Setup -> Core Action -> Aha Moment. Target Day 1 activation of 30-50%. Time to value: <5 minutes for simple tools.
- **Habit Loops** — Cue -> Routine -> Reward. Start with continuous rewards, transition to variable rewards. Build investment to increase switching costs.
- **PLG Flywheel** — Acquisition -> Activation -> Retention -> Revenue -> Referral -> (back to Acquisition). Each stage feeds the next.
- **Growth Loop Types** — Viral loops (Calendly), content loops (Pinterest), data loops (Waze), paid loops (B2B SaaS)
- **7 Engagement Improvement Strategies** — Move users to existing features, build new use cases, increase switching costs, improve time fitment, build virtuous loops, introduce variable rewards, build continuous experiences

**Templates included:** B=MAT diagnostic template, activation checklist, habit loop design canvas, growth loop identification worksheet, PLG metrics dashboard.

---

## 18. Data Analysis

**Analyze product data using cohort analysis, funnel analysis, retention curves, and metric decomposition.**

Turn data into decisions with practical SQL patterns.

**When to use:** Investigating why a metric changed. Building cohort or funnel analyses. Setting up retention analysis. Designing analytics dashboards. Understanding which segments are most valuable.

**Key frameworks:**
- **Cohort Analysis** — Group users by signup date, track behavior over time. Improving cohorts = product getting better. Declining = something broke.
- **Funnel Analysis** — Map conversion rates at each stage. Find the biggest drop x easiest to fix = highest priority optimization.
- **Retention Curves** — Flattening = PMF exists. Declining to zero = no PMF. Smile curve (uptick) = strong PMF. Benchmarks by product type included.
- **Segmentation Analysis** — Always segment before acting on averages. An average of 30% could mean 60% for one segment and 10% for another.
- **Metric Decomposition (RCA)** — What changed -> When -> Where in funnel -> Who is affected -> Why? Systematic root cause analysis.
- **Dashboard Design** — Tier 1 (daily): North Star + errors. Tier 2 (weekly): AARRR + experiments. Tier 3 (monthly): cohorts + revenue + NPS.

**Templates included:** Cohort table template, funnel analysis worksheet with SQL patterns, retention benchmarks by product type, segmentation dimensions guide, metric decomposition process, dashboard layout template.

---

# Installation

## Claude Code
```bash
cp -r product-management-skills/.claude/skills/* your-project/.claude/skills/
```

## Cursor / VS Code with Claude Extension
Place the skill files in your project's `.claude/skills/` directory. The skills will be available as slash commands.

## Other AI Agents
Each `SKILL.md` file is a self-contained prompt. You can:
- Copy the content into your agent's system prompt
- Reference it as a file in your agent's context
- Adapt the frontmatter to your agent's skill format

The skills follow the open Agent Skills standard at agentskills.io.

---

# Credits

Frameworks and content synthesized from:
- awesome-pm-skills — PM Curve courses by Deepak Singh
- productskills — Product management skills taxonomy
- Referenced books: Obviously Awesome (April Dunford), Good Strategy/Bad Strategy (Richard Rumelt), Playing to Win (A.G. Lafley & Roger Martin), The Mom Test (Rob Fitzpatrick), Shape Up (Ryan Singer), 7 Powers (Hamilton Helmer), Inspired (Marty Cagan)

---

MIT License
