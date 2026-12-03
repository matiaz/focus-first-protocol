# Focus First Protocol

An open, versioned protocol for meetings: **meet less, meet shorter, and protect the hours where
real work happens.**

English · [Español](es/README.md) · [Português](pt/README.md) · [Français](fr/README.md) · [Deutsch](de/README.md)

> Version 1.0.1 · Released 2026-12-03 · [Read the spec](SPEC.md) · [Releases](https://github.com/matiaz/focus-first-protocol/releases)

## The idea

Most workdays are cut into pieces by meetings, and every meeting costs more than its length. There
is the hour before it, when starting anything deep feels pointless. There is the time after it,
spent getting back into what you were doing. And there are the long, quiet blocks it breaks, which
are where hard work gets done.

The Focus First Protocol makes focus the default and meetings the exception.

**Every person starts the day with an uninterrupted Morning Block that lasts until lunch.** Start
at 7:00 or at 10:00, it is your choice, and you get four or five hours of real work before your
first break. Meetings come after lunch. They are short, they start on time, they have a written
purpose, and they end with a written outcome. Most topics never need a meeting at all, because they
are settled in writing first.

## The rules

| # | Rule | Level |
|---|---|---|
| [R1](rules/R01-morning-block.md) | **Morning Block.** No meetings before lunch. | MUST |
| [R2](rules/R02-fifteen-minute-cap.md) | **Fifteen-minute cap.** Meetings last 15 minutes at most and end on time. | MUST |
| [R3](rules/R03-five-minute-rule.md) | **Five-minute rule.** If anyone is more than 5 minutes late, the meeting is cancelled and continues in writing. No rescheduling. | MUST |
| [R4](rules/R04-async-first.md) | **Async first.** Every topic starts in writing. Meet only after three written exchanges fail. | MUST |
| [R5](rules/R05-no-brief-no-meeting.md) | **No brief, no meeting.** The invite states the decision and links a one-page brief. | MUST |
| [R6](rules/R06-five-attendees.md) | **Five attendees at most.** One decider, and no optional attendees. | MUST |
| [R7](rules/R07-no-same-day-booking.md) | **No same-day booking.** Ad-hoc calls need written consent. | MUST |
| [R8](rules/R08-afternoon-window.md) | **Afternoon window.** Meetings are batched into 20-minute slots: 15 minutes of meeting plus a 5-minute break. | SHOULD |
| [R9](rules/R09-meeting-free-day.md) | **Meeting-free day.** At least one full day a week. | SHOULD |
| [R10](rules/R10-status-is-written.md) | **Status is written.** No status meetings, and no stand-ups. | MUST |
| [R11](rules/R11-cameras-off.md) | **Cameras off by default.** On only when needed or wanted. | MUST |
| [R12](rules/R12-right-to-decline-and-leave.md) | **Right to decline and to leave.** Naming the rule is enough. | MUST |
| [R13](rules/R13-outcome-record.md) | **Outcome Record.** A short written result within 2 hours, or the meeting never happened. | MUST |
| [R14](rules/R14-recurring-meetings-expire.md) | **Recurring meetings expire** after 30 days unless renewed. | MUST |
| [R15](rules/R15-extended-session.md) | **Extended Session.** Up to 60 minutes, at most once a week per person. | MAY |
| [R16](rules/R16-emergency-override.md) | **Emergency override.** For outages and safety only, and always logged. | MAY |

Each rule links to its rationale: why it works, what the research says, its benefits, how to apply
it, and answers to common objections.

## Why trust it

Every rule cites its sources and rates its evidence honestly. None of the three core rules has
been tested directly by research. They rest on what is known about interruptions, attention, time
of day and lateness, and we say so on each page.

We also list popular productivity claims that we deliberately *do not* use, because their sources
do not support them, like the famous "23 minutes to refocus". See [docs/evidence.md](docs/evidence.md).

## Adopt it

**As a team:** fill in the [adoption statement](templates/adoption.md), publish it, and follow the
[adoption guide](docs/adoption-guide.md). Then say:

> We follow the [Focus First Protocol v1.0](https://github.com/matiaz/focus-first-protocol/blob/main/SPEC.md).

**On your own:** protect your Morning Block, ask for briefs, and send Outcome Records. The
[adoption guide](docs/adoption-guide.md#on-your-own) shows how.

**Templates:** [Meeting Brief](templates/meeting-brief.md) ·
[Outcome Record](templates/outcome-record.md) · [Adoption statement](templates/adoption.md)

## Repository layout

```
SPEC.md            The normative protocol: rules, definitions, conformance, versioning
rules/             One page per rule: why it works, evidence, benefits, how to apply
templates/         Meeting Brief, Outcome Record, adoption statement
docs/evidence.md   Every source, and the claims we deliberately do not use
docs/adoption-guide.md   Rolling it out to a team, or following it on your own
```

## Contributing

Improvements are welcome, especially evidence: new studies, better sources, or corrections. See
[CONTRIBUTING.md](CONTRIBUTING.md).

## License

[CC BY 4.0](LICENSE). Use it, adapt it and translate it, including commercially, as long as you
credit the Focus First Protocol and link to this repository.
