# Product Management Skills

18 PM frameworks as AI agent skills. Each skill is a structured, template-rich guide that any AI coding agent can use to help you with product management work.

## Skill Map

| | DISCOVER | STRATEGIZE | BUILD | GROW |
|--|----------|-----------|-------|------|
| 1 | [User Interviewing](#pm-user-interviewing) | [Product Strategy](#pm-product-strategy) | [Prioritization](#pm-prioritization) | [Product Launch](#pm-product-launch) |
| 2 | [Jobs-to-be-Done](#pm-jobs-to-be-done) | [Product Positioning](#pm-product-positioning) | [Decision Making](#pm-decision-making) | [Metrics Frameworks](#pm-metrics-frameworks) |
| 3 | [Competitive Intelligence](#pm-competitive-intelligence) | [OKRs & Goals](#pm-okrs-and-goals) | [Stakeholder Management](#pm-stakeholder-management) | [Experimentation](#pm-experimentation) |
| 4 | [Market Sizing](#pm-market-sizing) | [Pricing](#pm-pricing) | [Roadmap Communication](#pm-roadmap-communication) | [Growth & PLG](#pm-growth-and-plg) |
| 5 | [Design Thinking](#pm-design-thinking) | | | [Data Analysis](#pm-data-analysis) |

## Quick Start

### 1. Clone this repo
```bash
git clone https://github.com/yourusername/product-management-skills.git
```

### 2. Copy the skills into your project
```bash
cp -r product-management-skills/.claude/skills/* your-project/.claude/skills/
```

### 3. Use the skills
```
/product-management how do I prioritize my backlog?
```
Or invoke any sub-skill directly:
```
/pm-prioritization
```

## How It Works

**Master Router:** The `/product-management` skill detects your question's topic and loads the right sub-skill automatically. It uses keyword matching across 4 domains with a 3-tier fallback: direct keyword match, domain match, or clarifying question.

**Independent Invocation:** Each sub-skill (e.g., `/pm-prioritization`, `/pm-growth-and-plg`) has its own `SKILL.md` frontmatter and works standalone.

## Skill Index

| Skill | Domain | Key Frameworks | Lines |
|-------|--------|---------------|-------|
| `pm-user-interviewing` | Discover | Mom Test, Five Questions, Superhuman PMF Survey, GAPS | ~150 |
| `pm-jobs-to-be-done` | Discover | JTBD, Forces of Progress, Switch Interviews, ODI | ~160 |
| `pm-competitive-intelligence` | Discover | Market Mapping, Win/Loss, 7 Powers, Porter's Five Forces | ~170 |
| `pm-market-sizing` | Discover | TAM/SAM/SOM, Revenue Ceiling, 5-Animal Model | ~150 |
| `pm-design-thinking` | Discover | Double Diamond, Empathy Maps, Journey Maps, HMW, Design Sprints | ~160 |
| `pm-product-strategy` | Strategize | Strategy Kernel, Playing to Win, LNO, 6Q Framework | ~170 |
| `pm-product-positioning` | Strategize | Obviously Awesome (5 Components), Counter-Positioning, 5 Rules | ~160 |
| `pm-okrs-and-goals` | Strategize | OKR Anatomy, Cascading, Grading, Anti-Patterns | ~170 |
| `pm-pricing` | Strategize | Van Westendorp, MaxDiff, Leaders/Fillers/Killers, PLG Pricing | ~170 |
| `pm-prioritization` | Build | RICE, Kano, Value/Effort, Shape Up Appetite, ReCURS | ~170 |
| `pm-decision-making` | Build | One-Way/Two-Way Doors, SPADE, 5 Whys, RAPID | ~160 |
| `pm-stakeholder-management` | Build | RACI, Minto Pyramid, Reverse-Z, Managing Up, CLT | ~160 |
| `pm-roadmap-communication` | Build | Now/Next/Later, WIP Limits, Audience Formats, Saying No | ~160 |
| `pm-product-launch` | Grow | Launch Tiers, MVP Validation, Beta Strategy, Launch Playbook | ~170 |
| `pm-metrics-frameworks` | Grow | North Star, AARRR, Metric Trees, GLD, Counter-Metrics | ~160 |
| `pm-experimentation` | Grow | Hypothesis Design, Sample Sizing, A/B Testing, Guardrails | ~170 |
| `pm-growth-and-plg` | Grow | B=MAT, Habit Loops, PLG Flywheel, Retention, Engagement | ~180 |
| `pm-data-analysis` | Grow | Cohort Analysis, Funnel Analysis, Retention Curves, SQL | ~180 |

## Installation

### Claude Code
Copy the `.claude/skills/` directory into your project:
```bash
cp -r product-management-skills/.claude/skills/* your-project/.claude/skills/
```

### Cursor / VS Code with Claude Extension
Place the skill files in your project's `.claude/skills/` directory. The skills will be available as slash commands.

### Other AI Agents
Each `SKILL.md` file is a self-contained prompt. You can:
- Copy the content into your agent's system prompt
- Reference it as a file in your agent's context
- Adapt the frontmatter to your agent's skill format

## Example Invocations

**Strategic question:**
```
/product-management Should we enter the SMB market?
→ Routes to pm-product-strategy (6Q Framework)
```

**Tactical question:**
```
/product-management How do I prioritize these 10 feature requests?
→ Routes to pm-prioritization (RICE scoring)
```

**Direct skill invocation:**
```
/pm-experimentation I want to A/B test our new onboarding flow
→ Walks through hypothesis design, sample sizing, and experiment setup
```

## What Each Skill Includes

Every skill follows a consistent structure:
- **When to Use** — Situations where this skill applies
- **Step-by-step process** — Numbered steps with templates and `[placeholder]` markers
- **Frameworks with worked examples** — Real numbers, not abstract theory
- **Which Framework to Choose** — Decision guidance for picking the right approach
- **Common Mistakes** — Anti-patterns and how to avoid them

## Credits

Frameworks and content synthesized from:
- [awesome-pm-skills](https://github.com/menkesu/awesome-pm-skills) — PM Curve courses by Deepak Singh
- [productskills](https://github.com/assimovt/productskills) — Product management skills taxonomy
- Referenced books: *Obviously Awesome* (April Dunford), *Good Strategy/Bad Strategy* (Richard Rumelt), *Playing to Win* (A.G. Lafley & Roger Martin), *The Mom Test* (Rob Fitzpatrick), *Shape Up* (Ryan Singer), *7 Powers* (Hamilton Helmer), *Inspired* (Marty Cagan)

## License

MIT License. See [LICENSE](LICENSE) for details.
