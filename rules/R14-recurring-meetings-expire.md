# R14. Recurring meetings expire

> Every recurring meeting ends after 30 days at most. To keep it, the organizer renews it with a new
> brief explaining why it is still needed.

**Level:** MUST · **Evidence:** Practice · [Spec](../SPEC.md#r14-recurring-meetings-expire--must)

## Why it works

Recurring meetings are created for a reason, and they outlive that reason. Nobody cancels a weekly
sync once its purpose is gone: cancelling feels like a statement, while keeping it feels free. So
calendars fill up with meetings that nobody would book today.

An expiry date flips the default. Instead of someone having to justify cancelling, the organizer
has to justify keeping it. Every 30 days, each recurring meeting has to earn its place again.

## What the evidence says

- **Shopify's calendar purge.** In January 2023 Shopify deleted every recurring meeting with 3 or
  more people, with a two-week cooling-off period before any could be re-added. The company later
  reported deleting 322,000 hours of meetings, "the equivalent of adding 150 new workers". These
  are company-reported figures, and reported drops in meeting time conflict (14% vs 33%).
  <https://www.npr.org/2023/02/15/1156804295/shopify-delete-meetings-zoom-virtual-productivity>
  · <https://fortune.com/2023/07/12/remote-work-zoom-meeting-shopify-cost-calculator-modern-work-broken/>
- **Meetings should stop when their purpose ends.** Musk's 2018 Tesla email: meeting frequency
  should "drop rapidly once the urgent matter is resolved" (press reproduction of a leaked email).
  <https://www.inc.com/marcel-schwantes/5-productivity-tips-from-elon-musks-leaked-email-to-tesla-employees.html>

**Limits.** Shopify ran a one-time purge; we make it permanent. The 30-day period is a design
choice.

## Benefits

- Calendars stay clean without anyone having to clean them.
- Every remaining recurring meeting has a current reason to exist.
- Attendees get a regular, legitimate moment to opt out.

## How to apply

1. When you create a recurring meeting, set its end date no more than 30 days out.
2. Before it expires, decide whether it is still needed. If so, write a new brief explaining why,
   and send a new series.
3. When your team adopts the protocol, cancel every existing recurring meeting and wait two weeks
   before rebooking any (see the [adoption guide](../docs/adoption-guide.md)).

## Objections

**"Our weekly 1:1 is always needed."** Then renewing it takes one line. The point is not to kill
useful meetings; it is to make sure each one is still a choice.
