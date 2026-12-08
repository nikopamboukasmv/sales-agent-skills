# Sales Agent Skills — free SKILL.md skills for B2B sales agents

Three working [Agent Skills](https://agentskills.io) (SKILL.md format) that give an AI agent a sales discipline: research an account without inventing its facts, score a lead on evidence instead of enthusiasm, and write follow-ups that stop when they should.

These are plain Markdown instruction files — not software, not a subscription. They run in Claude Code, Cursor, Codex CLI, OpenCode, and the other tools that read the Agent Skills spec, or in any custom stack that can hold a system prompt.

## The free skills

| Skill | Job | Fires when |
|---|---|---|
| `prospect-researcher` | Builds a sourced account brief: ICP gate first, dated signals with sources, problem hypotheses labeled as hypotheses, a "do not claim" section in every brief | An account is queued for outreach |
| `lead-qualifier` | Scores accounts and replies 0–100 (fit, problem, timing, access), routes book / develop / nurture / disqualify, with reason codes and a handoff format | A lead or reply needs a decision |
| `follow-up-writer` | Writes the five follow-up touch types (bump, value-add, breakup ×2, re-engage, no-show recovery) inside a cadence with stop rules | A follow-up touch is due |

## Install (10 minutes)

1. **Folder-per-skill:** each skill lives in its own folder named exactly as its `name:` field, with the SKILL.md inside. Keep that structure when you copy.
2. **Claude Code:** copy the three folders into your project's `.claude/skills/` (or `~/.claude/skills/` for all projects). The skills activate automatically when a task matches their descriptions.
3. **Cursor / Codex / OpenCode / other SKILL.md hosts:** place the folders in the host's skills directory (each host documents its path; the folder format is identical).
4. **Custom stacks (n8n, Make, your own framework):** load the SKILL.md body as the agent's instruction set for that task and pass the inputs it names.
5. **Test before trusting:** run each skill once on a fictional thread and read the output against its own output format. A skill that doesn't follow its format on a test doesn't go near a live inbox.

## Inputs the skills require

The skills refuse to work from invented facts. They need two input files, in whatever form your stack uses:

**1. A PRODUCT-FACTS file** — verified capabilities (with evidence), pricing with its conditions, customers you may name, and a NEVER-claim list:

```
# Product Facts — [Product]  (verified: [date], owner: [name])
## What it is: [one factual paragraph]
## Verified capabilities: [capability — evidence]
## Pricing the agent may state: [figures + conditions]
## Customers the agent may name: [permitted names only]
## NEVER claim: [ROI figures, integrations, discounts, comparisons not listed above]
```

**2. An ICP file** — pass/fail firmographic and technographic tests, persona priority order, signal priorities, and hard disqualifiers. If a field can't be tested ("values innovation"), rewrite it until it can.

**Optional:** a VOICE file (length caps, forbidden openers/closers, sign-off format). `follow-up-writer` uses it; without it, the skill applies its built-in caps.

## The full pack

The complete **Sales Agent Skills** pack adds the two remaining skills — `objection-handler` (classifies objections into 6 classes, applies LAER/JOLT, drafts only from verified facts, escalates on defined triggers) and `reply-triager` (an 11-class reply taxonomy with routing and SLAs; suppressions and complaints processed before everything) — plus the setup & customization guide: install paths, input templates, five customization worksheets, and the suppression drill.

**Full pack, $29:** https://veronique2320.gumroad.com/l/nkjmea

The five skills chain into one outbound loop: prospect-researcher briefs the account → lead-qualifier gates it → your outreach sends → reply-triager clears the inbox → objection-handler and follow-up-writer work the thread.

## Honest limits

- The skills encode judgment; they don't supply your facts. A thin facts file produces thin, hedged output — by design.
- They are Markdown instructions, not software: no analytics, no sending, no CRM writes except where your stack performs the actions their outputs specify.
- Run them under human approval for anything a prospect will read.
- Sales law and outreach regulation vary by jurisdiction; the skills enforce suppression and honesty, but your compliance review is yours.

## License

Free for personal and commercial use. Attribution appreciated, not required.
