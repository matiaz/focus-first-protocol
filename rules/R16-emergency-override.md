# R16. Emergency override

> In a real emergency (an outage or security incident affecting users, or a risk to someone's
> safety or health), the people handling it may suspend the timing rules. Every override is logged
> and reviewed monthly.

**Level:** MAY · **Evidence:** Design choice · [Spec](../SPEC.md#r16-emergency-override--may)

## Why it exists

Strict rules without an escape hatch break at the first real crisis. Then people decide the rules
were never serious, and they stop following them. A narrow, explicit override lets the protocol
survive emergencies intact.

The definition is deliberately narrow. "The client is upset" or "the deadline moved" is not an
emergency; those are planning problems, and they go through the normal rules. Only two things
qualify: users or customers are affected by an outage or a security incident, or someone's safety
or health is at risk.

## What can be suspended

| Suspended during an emergency | Still applies |
|---|---|
| R1 Morning Block, R2 15-minute cap, R3 five-minute rule, R4 async first, R5 brief, R6 attendee limit, R7 same-day booking, R8 window, R9 meeting-free day, R15 Extended Session limits | R10 status is written, R11 cameras off, R12 right to leave once you are no longer needed, R13 Outcome Record, R14 recurring expiry |

The Outcome Record still applies. After an incident, it becomes the starting point for the
post-incident review.

## Evidence

None is claimed. This rule exists to keep the rest of the protocol credible.

## How to apply

1. Whoever calls the emergency posts it in the shared override log:

   ```
   OVERRIDE (R16) · <YYYY-MM-DD HH:MM> · @who
   Emergency:  <outage / security / safety>, <one line>
   Suspended:  <rules>
   ```

2. When the emergency ends, post the end time and the Outcome Record.
3. Once a month, the team reviews the log. Frequent overrides point to a planning or reliability
   problem worth fixing. They are not a reason to drop the protocol.
