# drill-loop

An [Agent Skill](https://agentskills.io) that turns your AI assistant into a drill coach: short reps answered cold, immediate correction in a fixed shape, circle-backs on whatever you got wrong, a mixed recap at the end, and a pattern sheet to review later.

It works for technical topics (APIs, SQL, Python, data modelling, system design) and for spoken skills (interview answers, pitches, explanations).

## The loop

1. **Real attempt first:** find the actual gaps, not guessed ones.
2. **Small circles:** one concept per rep, one question at a time, answered cold.
3. **Correct immediately:** what's right → the fix → the corrected version → a named rule.
4. **Circle back on the miss only:** 2-3 quick variants until it holds.
5. **Layer up:** names → keys → full code; one-liners → whole functions.
6. **Name the patterns:** short labels you can recall under pressure.
7. **Sundae set:** a rapid mixed recap to close each session.
8. **Write it down:** a pattern sheet to reread before the real thing.

## Install

The skill is the `drill-loop/` folder. Copy that folder to where your tool looks for skills.

| Tool | Where |
|---|---|
| **Claude Code** (all projects) | `~/.claude/skills/drill-loop/` |
| **Claude Code** (one project) | `<project>/.claude/skills/drill-loop/` |
| **Kiro** (all workspaces) | `~/.kiro/skills/drill-loop/` |
| **Kiro** (one workspace) | `<workspace>/.kiro/skills/drill-loop/` |
| **Claude.ai** | Zip the `drill-loop/` folder and upload it under Settings › Capabilities › Skills (if your plan or org allows custom skills) |

For example:

```sh
git clone https://github.com/riankawahara/drill-loop-skill.git
mkdir -p ~/.claude/skills && cp -R drill-loop-skill/drill-loop ~/.claude/skills/
```

## Use

Just ask. For example:

- "Drill me on HTTP status codes"
- "I keep messing up Python slicing, test me"
- "Here are my notes on our data model, quiz me until it sticks"
- "Run a mock: ask me behavioural questions and correct my answers"

## What's inside

```
drill-loop/
├── SKILL.md                     the method and how to run a session
└── references/
    ├── gold-standard.md         the 40 reps rated top marks: the reference for a good rep
    ├── samples.md               12 reps in the same style on other topics
    ├── examples.md              shorter anonymised exchanges on other subjects
    ├── pattern-cards.md         the end-of-session sheet and flashcard format
    └── spoken.md                drilling interview answers and other spoken skills
```

## Data for other models

`data/sample-reps.jsonl` holds the sample reps as one JSON object per line (`topic`, `question`, `answer`, `feedback`, `verdict`, `rule`), for few-shot prompts or fine-tuning a coach in any LLM. The skill itself doesn't load it.

## License

MIT
