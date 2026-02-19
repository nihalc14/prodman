# Contributing to Product Management Skills

Thank you for contributing! This guide covers how to add new skills, improve existing ones, and maintain quality.

## Adding a New Skill

### 1. Create the Skill Directory
```bash
mkdir .claude/skills/pm-your-skill-name/
```

### 2. Write SKILL.md

Use this template:

```markdown
---
name: pm-your-skill-name
description: "One-line description of what the skill does and key frameworks it covers."
user-invocable: true
argument-hint: "[what the user should provide]"
---

# Skill Title

Help the user [what this skill does] using [key frameworks].

## When to Use

- Situation 1
- Situation 2
- Situation 3

## Step 1: [First Step]

### Framework Name
[Explanation with template]

### Template
\```
[Fillable template with [placeholder] markers]
\```

## Step 2: [Second Step]
...

## Which Framework to Choose

| Situation | Framework | Why |
|-----------|-----------|-----|
| ... | ... | ... |

## Common Mistakes

1. **[Mistake]** — [Why it's wrong and what to do instead]
2. ...
```

### 3. Update the Router

Add your skill to `.claude/skills/product-management/SKILL.md`:
- Add a row to the appropriate domain's routing table
- Include 5-8 trigger keywords

### 4. Update README

Add your skill to:
- The Skill Map table
- The Skill Index table

## Improving Existing Skills

The best improvements add:

- **Worked examples with real numbers** — Abstract theory is less useful than "here's how RICE scoring works with actual data"
- **Templates with [placeholder] markers** — Users should be able to fill in the blanks
- **Decision guidance** — "Which framework to choose" tables help users pick the right tool
- **Anti-patterns** — What NOT to do is as valuable as what to do
- **Industry-specific examples** — B2B SaaS, marketplace, consumer app variants

## Style Guide

### Write for AI Agents
These skills are read by AI agents, not humans browsing a wiki. This means:

- **Be specific and actionable.** "Improve retention" is vague. "Calculate D7 retention by cohort and identify the cohort with the steepest drop" is actionable.
- **Include templates.** Agents can fill in templates. They struggle with vague instructions.
- **Use tables for decision logic.** "If X, use Y" tables are easier for agents to follow than prose paragraphs.
- **Keep under 200 lines.** Longer skills get truncated by context windows. If a skill exceeds 200 lines, split it.

### Formatting Rules
- Use `##` for main sections, `###` for subsections
- Use tables for comparisons and decision guidance
- Use code blocks for templates and formulas
- Use `[placeholder]` markers for user-fillable content
- Include frontmatter: `name`, `description`, `user-invocable: true`

### Content Rules
- Every framework needs a "When to Use" context
- Every template needs a worked example
- Every skill needs a "Common Mistakes" section
- Cite sources when referencing specific books or authors
- Don't duplicate content across skills — link instead

## Quality Checklist

Before submitting a PR, verify:

- [ ] SKILL.md has valid frontmatter (`name`, `description`, `user-invocable: true`)
- [ ] File is between 100-200 lines
- [ ] Includes "When to Use" section
- [ ] Has at least 2 frameworks with templates
- [ ] Includes "Which Framework to Choose" decision table
- [ ] Includes "Common Mistakes" section (3+ mistakes)
- [ ] Has at least 1 worked example with real numbers
- [ ] Router in `product-management/SKILL.md` includes the skill
- [ ] README.md skill index is updated
- [ ] No broken links or references

## Reporting Issues

If you find an error in a framework, a missing template, or an unclear instruction, please open an issue with:
- Which skill file is affected
- What's wrong or missing
- Suggested fix (if you have one)
