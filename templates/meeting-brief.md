# Meeting Brief template

Required by [R5](../rules/R05-no-brief-no-meeting.md). One page at most. Link it from the invite,
and put the "Decision needed" line in the invite itself.

```
BRIEF · <Topic> · <YYYY-MM-DD HH:MM> · 15 min

Decision needed:  <one question that ends in a decision>
Decider:          @name
Attendees:        @name (why needed), @name (why needed)   ← 5 at most, decider included
Context:          - <at most 5 bullets a reader needs to decide>
Options:          1. <option> 2. <option>
Recommendation:   <option and why, or "None">
Written so far:   <link to the thread where the topic started (R4)>
```

## Example

```
BRIEF · Billing retries · 2026-12-04 14:20 · 15 min

Decision needed:  Do we retry failed card payments automatically, and how many times?
Decider:          @ana
Attendees:        @luis (owns billing service), @marta (support volume data)
Context:          - 4% of renewals fail on the first charge attempt
                  - Support handles ~120 failed-payment tickets a month
                  - Our payment provider supports scheduled retries at no extra cost
Options:          1. No retries (today)  2. 3 retries over 7 days  3. 5 retries over 14 days
Recommendation:   2: recovers most failures without holding accounts open for two weeks
Written so far:   #billing thread, 2026-12-02
```
