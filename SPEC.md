# Focus First Protocol: Specification

| | |
|---|---|
| Version | 1.0.1 |
| Status | Released |
| Date | 2026-12-03 |
| License | [CC BY 4.0](LICENSE) |
| Translations | [Español](es/SPEC.md) · [Português](pt/SPEC.md) · [Français](fr/SPEC.md) · [Deutsch](de/SPEC.md) |

## 1. Purpose

The Focus First Protocol (FFP) is a set of rules for meetings. It makes focused work the default and
meetings the exception. When people do meet, the meeting is short, starts on time, has a written
purpose, and ends in a written outcome.

The protocol rests on one idea: **every person starts the day with an uninterrupted block of work
that lasts until lunch.** Every other rule protects that block, or keeps the meetings that remain
small enough to fit in the afternoon.

## 2. Conventions

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as described in
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)
when, and only when, they appear in capitals.

This English text is normative. Translations are provided for convenience; where they differ, the
English text prevails.

Each rule links to a page explaining why it exists, what the evidence says, and how to apply it.
Evidence ratings are defined in [section 8](#8-evidence-ratings).

## 3. Scope

The protocol governs **internal meetings**: meetings in which every attendee belongs to the adopting
team or organization.

- External meetings (customers, partners, vendors, job candidates) are out of scope. Adopters SHOULD
  apply R1 to them wherever they control the time.
- Social gatherings that are not about work (lunches, celebrations) are out of scope.

## 4. Definitions

- **Meeting**: any synchronous conversation about work between two or more people, scheduled or
  not, in person, by phone or by video.
- **Ad-hoc call**: a meeting that starts without a calendar invite.
- **Organizer**: the person who books the meeting. The organizer is also an attendee.
- **Attendee**: anyone invited to a meeting. Every attendee is required; there are no optional
  attendees.
- **Lunch time**: the time each person declares for lunch. If none is declared, it is 12:00 to 13:00
  in the person's local time zone.
- **Morning Block**: the time from the start of a person's working day until the end of their lunch
  time.
- **Brief**: the written document that justifies a meeting ([template](templates/meeting-brief.md)).
- **Outcome Record**: the written result of a meeting ([template](templates/outcome-record.md)).
- **Shared channel**: a written place the whole team can read, such as a team chat channel, a
  shared document or a ticket. A direct message is not a shared channel.
- **Written exchange**: one message and its reply.
- **Emergency**: as defined in R16.

## 5. Rules

### R1. Morning Block · MUST

1. A meeting MUST NOT be scheduled, requested or held before the end of any attendee's lunch time.
2. Each person MUST declare their lunch time where colleagues can see it, such as their calendar's
   working hours.
3. Each person MAY start their working day whenever they choose. Their Morning Block starts with it.
4. Across time zones, a meeting MAY only be placed where every attendee's Morning Block has ended
   and no attendee's working day has.

Why: [rules/R01-morning-block.md](rules/R01-morning-block.md)

### R2. Fifteen-minute cap · MUST

1. A meeting MUST be booked for 15 minutes or less.
2. A meeting MUST end at its booked time, finished or not. Unfinished topics continue in writing.
3. Only an Extended Session (R15) may run longer.

Why: [rules/R02-fifteen-minute-cap.md](rules/R02-fifteen-minute-cap.md)

### R3. Five-minute rule · MUST

1. A meeting starts at its booked time. Nobody waits for late attendees.
2. If any attendee, the organizer included, has not joined 5 minutes after the start, the meeting is
   cancelled.
3. A cancelled meeting MUST NOT be rescheduled. The topic continues in writing: the organizer MUST
   post the brief in a shared channel within 2 hours, and the decision is made there.

Why: [rules/R03-five-minute-rule.md](rules/R03-five-minute-rule.md)

### R4. Async first · MUST

1. Every topic MUST start in writing, in a shared channel.
2. A meeting MAY be booked only when:
   1. three written exchanges have not resolved the topic, or
   2. the topic is sensitive and personal (feedback, conflict, wellbeing), and writing it down
      would harm the people involved.

Why: [rules/R04-async-first.md](rules/R04-async-first.md)

### R5. No brief, no meeting · MUST

1. Every meeting invite MUST state, in one sentence, the decision the meeting will make, and MUST
   link a brief.
2. A brief MUST fit on one page and follow the [brief template](templates/meeting-brief.md).
3. Attendees MUST read the brief before the meeting. Meeting time is for deciding, not presenting.

Why: [rules/R05-no-brief-no-meeting.md](rules/R05-no-brief-no-meeting.md)

### R6. Five attendees at most · MUST

1. A meeting MUST NOT have more than 5 attendees, the organizer included.
2. The brief MUST name exactly one decider and give the reason each other attendee is needed.
3. People who only need to know the result MUST NOT be invited. They read the Outcome Record.

Why: [rules/R06-five-attendees.md](rules/R06-five-attendees.md)

### R7. No same-day booking · MUST

1. A meeting MUST be booked before the end of the previous working day of every attendee.
2. An ad-hoc call MUST NOT start without the written consent of everyone involved. No answer means
   no. An ad-hoc call with consent is exempt from clause 1 only; every other rule applies to it.

Why: [rules/R07-no-same-day-booking.md](rules/R07-no-same-day-booking.md)

### R8. Afternoon window · SHOULD

1. Each team SHOULD declare one daily meeting window after the Morning Block, such as 14:00 to 16:00.
2. Meetings SHOULD be placed back to back inside the window, in 20-minute slots: 15 minutes of
   meeting and 5 minutes of break, starting at :00, :20 and :40.
3. Time outside the window SHOULD be treated as focus time.

Why: [rules/R08-afternoon-window.md](rules/R08-afternoon-window.md)

### R9. Meeting-free day · SHOULD

1. Each team SHOULD declare at least one full working day per week with no meetings, Extended
   Sessions included.
2. A team MAY declare up to three.

Why: [rules/R09-meeting-free-day.md](rules/R09-meeting-free-day.md)

### R10. Status is written · MUST

1. Status updates, progress reports and announcements MUST be shared in writing, never in a
   meeting. This includes daily stand-ups.

Why: [rules/R10-status-is-written.md](rules/R10-status-is-written.md)

### R11. Cameras off by default · MUST

1. Cameras MUST be off by default.
2. An attendee MAY turn their camera on because they want to, or because the meeting needs it, such
   as to show a physical object or a whiteboard.
3. Attendees MUST NOT ask or expect anyone to turn their camera on.

Why: [rules/R11-cameras-off.md](rules/R11-cameras-off.md)

### R12. Right to decline and to leave · MUST

1. Anyone MAY decline an invite that breaks a MUST rule of this protocol. Naming the rule is the
   whole justification needed, such as "Declined: R5".
2. Any attendee MAY leave a meeting once they are no longer adding value.
3. Declining or leaving under this rule MUST NOT be held against anyone.

Why: [rules/R12-right-to-decline-and-leave.md](rules/R12-right-to-decline-and-leave.md)

### R13. Outcome Record · MUST

1. Every meeting that takes place MUST produce an Outcome Record, posted in a shared channel within
   2 hours of its end.
2. The organizer writes it, unless they name someone else at the start of the meeting.
3. It MUST follow the [Outcome Record template](templates/outcome-record.md): under 150 words, an
   empty section reads "None", and every action has one owner and one due date.
4. A meeting without an Outcome Record is treated as if it never happened: none of its decisions are
   binding.

Why: [rules/R13-outcome-record.md](rules/R13-outcome-record.md)

### R14. Recurring meetings expire · MUST

1. Every recurring meeting MUST end no more than 30 days after it starts or is last renewed.
2. Renewal requires a new brief explaining why the meeting is still needed. Attendees MAY decline
   it under R12.

Why: [rules/R14-recurring-meetings-expire.md](rules/R14-recurring-meetings-expire.md)

### R15. Extended Session · MAY

1. A meeting MAY run longer than R2 allows, up to 60 minutes, as an Extended Session.
2. An Extended Session MUST be labelled as such in its invite, MUST have a brief, and MUST NOT take
   place on a meeting-free day.
3. Each person MAY attend at most one Extended Session per week.
4. Every other rule applies to it.

Why: [rules/R15-extended-session.md](rules/R15-extended-session.md)

### R16. Emergency override · MAY

1. An emergency is either:
   1. a production outage or security incident that affects users or customers, or
   2. a risk to someone's safety or health.
   
   Nothing else is an emergency.
2. During an emergency, the people working on it MAY suspend R1 to R9 and R15.
3. Every override MUST be logged in a shared channel: who, when, which rules, and why.
4. The team SHOULD review its override log every month.

Why: [rules/R16-emergency-override.md](rules/R16-emergency-override.md)

## 6. Conformance and adoption

1. A team or organization conforms to FFP v1.0 when it applies every MUST rule.
2. A team MAY override any rule by publishing the override and its reason in an
   [adoption statement](templates/adoption.md). It then states "We follow FFP v1.0 with overrides"
   and links the statement.
3. When a team adopts the protocol, it SHOULD cancel all existing recurring meetings, wait two
   weeks, and rebook only the ones still needed, under these rules.
4. An individual MAY adopt the protocol for their own calendar, even if their team has not.
5. The reference wording is: "We follow the Focus First Protocol v1.0", with a link to this
   document.

## 7. Versioning

Versions are numbered `MAJOR.MINOR.PATCH`. Teams cite `MAJOR.MINOR` (for example "FFP v1.0"),
because only those numbers change the rules.

- **MAJOR** increases when a rule is removed, or when its meaning changes in a way that can break an
  existing adoption (for example, a SHOULD becomes a MUST, or a limit changes).
- **MINOR** increases for new SHOULD or MAY rules, clarifications that keep the meaning, and
  evidence updates.
- **PATCH** increases for changes that touch no rule: translations, typo fixes and broken links.
- Every version is tagged in the repository (for example `v1.0.1`) and published as a release with
  its changelog entry.
- Rule numbers are never reused. A removed rule keeps its number, marked as withdrawn.

## 8. Evidence ratings

Every rule page rates its evidence. The ratings are deliberately conservative.

| Rating | Meaning |
|---|---|
| Moderate | Peer-reviewed or large-sample research supports the rule's effect, but nobody has tested the rule itself. |
| Indirect | Research supports the mechanism the rule relies on. The rule has not been tested. |
| Practice | Companies document using it with good results, but there are no controlled data. |
| Weak | Rests on a heuristic or on small or vendor-run studies. |
| Design choice | No evidence is claimed. The rule exists to make the other rules work. |

No rule in v1.0 is rated "Strong", because none has been tested directly. See
[docs/evidence.md](docs/evidence.md) for every source and the list of popular claims we
deliberately do not use.
