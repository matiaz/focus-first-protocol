# Outcome Record template

Required by [R13](../rules/R13-outcome-record.md). Post it in a shared channel within 2 hours of
the meeting.

```
OUTCOME · <Topic> · <YYYY-MM-DD> · <minutes> · <attendees>

Decision:  <one line, or "None: <why>">
Details:   - <at most 3 bullets of context needed to act>
Actions:   - <task> · @owner · due <date>
Blockers:  - <what is blocked> · @owner who unblocks · needed by <date>
```

## Rules

- Under 150 words.
- Write "None" in an empty section; never remove the section.
- Every action has **one** owner (a person, never a team) and **one** date (never "ASAP").
- Every blocker names the person who can unblock it.
- Post it in a shared channel, never in a direct message, and link it from the original thread.

## Example

```
OUTCOME · Billing retries · 2026-12-04 · 15 min · @ana @luis @marta

Decision:  3 automatic retries over 7 days (days 1, 3, 7), then email the customer.
Details:   - Applies to renewals only, not first purchases
           - Accounts stay active during the retry period
Actions:   - Configure retry schedule in payment provider · @luis · due 2026-12-09
           - Update failed-payment email copy · @marta · due 2026-12-08
Blockers:  - Provider sandbox access for testing · @ana · needed by 2026-12-05
```
