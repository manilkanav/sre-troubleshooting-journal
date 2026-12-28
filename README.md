# SRE Troubleshooting Journal

I use this journal to track my [SadServers](https://sadservers.com/) attempts, record how I diagnosed each failure, and keep useful checks for next time.

## Log an attempt

1. Choose a folder under [incidents](incidents/) and save a copy of the template below. Use a filename like `2026-12-28-scenario-name-01.md`. Increment the last number for another attempt on the same day.
2. Add a row to [progress.md](progress.md) and link it to the write-up. Record unsuccessful attempts too.
3. Save reusable explanations in [knowledge-base](knowledge-base/), step-by-step procedures in [runbooks](runbooks/), and helper scripts in [scripts](scripts/).

## Attempt template

```markdown
# Scenario name

- Date (YYYY-MM-DD) —
- Scenario link —
- Time spent —
- Outcome —

## Symptoms
What was failing? What should have happened?

## Investigation
| Hypothesis | Command or check | What I observed | Next step |
| --- | --- | --- | --- |
| | | | |

## Root cause
What evidence confirmed the cause? What remains uncertain?

## Fix and verification
What did I change? How did I check the result?

## Next attempt
What would I check first next time?
```
