# R6. Five attendees at most

> No more than 5 people, the organizer included. One person decides; everyone else has a stated
> reason to be there. No optional attendees.

**Level:** MUST · **Evidence:** Weak · [Spec](../SPEC.md#r6-five-attendees-at-most--must)

## Why it works

Every extra person adds a voice to hear, an opinion to reconcile and another hour of total time
spent. A 15-minute meeting with 5 people already costs 75 minutes of the team's time.

Naming exactly one decider ends the most common reason meetings run long: nobody knows who decides,
so the discussion continues until everyone agrees, or until time runs out.

"Optional attendees" are the worst of both worlds. They feel pressure to attend and they rarely
contribute. Under this protocol, anyone who only needs the result reads the Outcome Record (R13).

## What the evidence says

- **Decision effectiveness drops with group size.** Bain's "rule of 7" says each member beyond
  seven reduces decision effectiveness by about 10%, and groups of 17 or more rarely decide
  anything (Blenko, Mankins & Rogers, *Decide & Deliver*). It is a consultancy heuristic; the
  underlying data were not published.
  <https://www.bain.com/insights/effective-decision-making-and-the-rule-of-7/>
- **Amazon's two-pizza teams.** "No team should be big enough that it would take more than two
  pizzas to feed them." <https://aws.amazon.com/executive-insights/content/amazon-two-pizza-team/>
- **Meeting cost scales with attendees.** 37signals: "Five people in a room for an hour isn't a one
  hour meeting, it's a five hour meeting." <https://37signals.com/how-we-communicate>
- **Meetings are usually bigger than this.** In Rogelberg's lateness study, the average meeting had
  8 attendees. <https://www.bps.org.uk/research-digest/scourge-meeting-late-comers>

**Limits.** The specific number is a heuristic. We chose 5, below Bain's 7, because a 15-minute
meeting has room for very few voices.

## Benefits

- Every attendee speaks and matters.
- Clear ownership of the decision.
- Large savings in total team time.

## How to apply

1. In the brief, name the decider and give each other attendee's reason in a few words.
2. If you need more than 5 people, split the topic, or keep it in writing.
3. Post the Outcome Record where everyone affected can read it.

## Objections

**"Everyone affected should be in the room."** Everyone affected should *know*. The Outcome Record
does that better than a crowded call does, and it lasts.

**"What about all-hands meetings?"** Announcements are status, and status is written (R10). If you
want a live Q&A, it is a social event in practice. Keep it rare and keep it out of the Morning
Block.
