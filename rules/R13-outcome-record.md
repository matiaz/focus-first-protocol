# R13. Outcome Record

> Every meeting produces a short written Outcome Record, posted in a shared channel within 2 hours.
> A meeting without one never happened.

**Level:** MUST · **Evidence:** Practice · [Spec](../SPEC.md#r13-outcome-record--must)

## Why it works

Decisions made out loud fade quickly. A week later, two attendees remember two different outcomes,
and the people who were not invited know nothing. A short written record fixes the decision, tells
everyone affected, and turns vague intentions into actions with an owner and a date.

The format is strict on purpose:

- **Decision** comes first, because a meeting exists to decide. If it keeps saying "None", that
  meeting should have been written instead.
- **One owner per action.** When a team owns an action, nobody owns it.
- **A date, never "ASAP".** A date can be checked; "ASAP" cannot.
- **Under 150 words**, so it gets written in two minutes and read in one.

Rule 4 ("a meeting without a record never happened") is what makes people actually write it.

## What the evidence says

- **Specific plans get done.** A meta-analysis of 94 tests found that plans specifying when, where
  and how improve goal attainment, with an effect size of d = 0.65 (Gollwitzer & Sheeran, 2006).
  An action with one owner and one date is that kind of plan.
  <https://www.socmot.uni-konstanz.de/publications/implementation-intentions-and-goal-achievement-meta-analysis-effects-and-processes>
- **37signals:** "Writing solidifies, chat dissolves." <https://37signals.com/how-we-communicate>
- **GitLab handbook.** Meetings are documented so that people who did not attend can follow and
  contribute. <https://handbook.gitlab.com/handbook/company/culture/all-remote/meetings/>

**Limits.** The format is our own. The evidence supports specific plans and written records in
general, not this template.

## Benefits

- No more "what did we decide?"
- People who were not invited stay informed, which keeps meetings small (R6).
- Actions get done, because each has one owner and one date.
- Over time, the Decision line shows which meetings were truly needed.

## How to apply

Use the [Outcome Record template](../templates/outcome-record.md):

```
OUTCOME · <Topic> · <YYYY-MM-DD> · <minutes> · <attendees>

Decision:  <one line, or "None: <why>">
Details:   - <at most 3 bullets of context needed to act>
Actions:   - <task> · @owner · due <date>
Blockers:  - <what is blocked> · @owner who unblocks · needed by <date>
```

1. The organizer writes it, unless they name someone else at the start.
2. Post it in the shared channel within 2 hours. Never in a direct message.
3. Write "None" in empty sections instead of removing them.
4. Link it from the thread where the topic started (R4).

## Objections

**"It's bureaucracy."** It takes two minutes. Compare that with a second meeting to remember what
the first one decided.
