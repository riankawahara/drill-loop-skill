# Pattern cards

The end-of-session sheet. Each pattern is one idea the learner drilled, written so it can be reread in two minutes before the real thing, or imported into a spaced-repetition app.

A pattern card is not a fixed question and answer. It holds the pattern, so a coach can generate a fresh rep from it each time instead of the learner memorising one answer.

## Fields

| Field | What goes in it |
|---|---|
| **Pattern** | A short name: "401 vs 403", "Partial unique index", "range end is exclusive" |
| **Seed rep** | One real question from the session that tests it |
| **Rule** | The one-line rule from the correction, the thing to remember |
| **My slips** | The learner's actual mistakes on it, verbatim where short ("`headers:` instead of `headers=`"). These are what the next rep should aim at |
| **Rubric** | What a correct answer must contain, as 2-4 checkable points |

## Sheet template

Group cards by topic, weakest topics first. Keep each card to a few lines.

```markdown
# Pattern sheet: <topic> (<date>)

## <Topic area>

### <Pattern name>
- **Rule:** <one line>
- **Seed:** <one question>
- **My slips:** <slip 1>; <slip 2>
- **Rubric:** <point>; <point>; <point>

## Habits to watch
- <the slips that showed up more than once, each with its rule>
```

## Example

```markdown
### 401 vs 403
- **Rule:** Would a fresh token fix it? Yes → 401. No → 403.
- **Seed:** Your token expired an hour ago and you call GET /v1/shelters/17. What code?
- **My slips:** said 403 for an expired token
- **Rubric:** applies the fresh-token test; 401 for missing, expired or wrong tokens; 403 for known-but-not-allowed
```

## Importing into a flashcard app

For Anki-style apps, put the pattern name and seed rep on the front, and the rule, slips and rubric on the back. If the app (or a coach) can generate variants, keep the card as a pattern rather than a fixed question.
