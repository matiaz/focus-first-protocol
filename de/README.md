# Focus First Protocol

[English](../README.md) · [Español](../es/README.md) · [Português](../pt/README.md) · [Français](../fr/README.md) · Deutsch

> Dies ist eine Übersetzung. Maßgeblich ist die englische Fassung; bei Abweichungen gilt der englische Text.

Ein offenes, versioniertes Protokoll für Meetings: **seltener treffen, kürzer treffen und die Stunden
schützen, in denen die eigentliche Arbeit passiert.**

> Version 1.0.1 · Veröffentlicht am 2026-12-03 · [Spezifikation lesen](SPEC.md) · [Releases](https://github.com/matiaz/focus-first-protocol/releases)

## Die Idee

Die meisten Arbeitstage werden von Meetings in Stücke zerlegt, und jedes Meeting kostet mehr als seine
Dauer. Da ist die Stunde davor, in der es sinnlos erscheint, etwas Anspruchsvolles anzufangen. Da ist
die Zeit danach, in der man wieder in das hineinfindet, woran man gerade gearbeitet hat. Und da sind
die langen, ruhigen Blöcke, die es unterbricht, in denen schwierige Arbeit erledigt wird.

Das Focus First Protocol macht Fokus zum Normalfall und Meetings zur Ausnahme.

**Jede Person beginnt den Tag mit einem ununterbrochenen Morgenblock, der bis zur Mittagspause
dauert.** Ob Sie um 7:00 oder um 10:00 beginnen, entscheiden Sie selbst, und Sie haben vier oder fünf
Stunden echte Arbeit vor Ihrer ersten Pause. Meetings kommen nach dem Mittagessen. Sie sind kurz,
beginnen pünktlich, haben einen schriftlichen Zweck und enden mit einem schriftlichen Ergebnis. Die
meisten Themen brauchen überhaupt kein Meeting, weil sie zuerst schriftlich geklärt werden.

## Die Regeln

| # | Regel | Stufe |
|---|---|---|
| [R1](rules/R01-morning-block.md) | **Morgenblock.** Keine Meetings vor der Mittagspause. | MUSS |
| [R2](rules/R02-fifteen-minute-cap.md) | **Fünfzehn-Minuten-Grenze.** Meetings dauern höchstens 15 Minuten und enden pünktlich. | MUSS |
| [R3](rules/R03-five-minute-rule.md) | **Fünf-Minuten-Regel.** Ist jemand mehr als 5 Minuten zu spät, wird das Meeting abgesagt und schriftlich fortgesetzt. Kein neuer Termin. | MUSS |
| [R4](rules/R04-async-first.md) | **Schriftlich zuerst.** Jedes Thema beginnt schriftlich. Ein Meeting gibt es erst, wenn drei schriftliche Austausche nicht ausreichen. | MUSS |
| [R5](rules/R05-no-brief-no-meeting.md) | **Kein Briefing, kein Meeting.** Die Einladung nennt die Entscheidung und verlinkt ein einseitiges Briefing. | MUSS |
| [R6](rules/R06-five-attendees.md) | **Höchstens fünf Teilnehmende.** Eine entscheidende Person und keine optionalen Teilnehmenden. | MUSS |
| [R7](rules/R07-no-same-day-booking.md) | **Keine Buchung am selben Tag.** Spontane Anrufe brauchen eine schriftliche Zustimmung. | MUSS |
| [R8](rules/R08-afternoon-window.md) | **Nachmittagsfenster.** Meetings werden in 20-Minuten-Slots gebündelt: 15 Minuten Meeting plus 5 Minuten Pause. | SOLLTE |
| [R9](rules/R09-meeting-free-day.md) | **Meetingfreier Tag.** Mindestens ein ganzer Tag pro Woche. | SOLLTE |
| [R10](rules/R10-status-is-written.md) | **Status wird schriftlich geteilt.** Keine Status-Meetings und keine Stand-ups. | MUSS |
| [R11](rules/R11-cameras-off.md) | **Kameras standardmäßig aus.** Nur an, wenn nötig oder gewünscht. | MUSS |
| [R12](rules/R12-right-to-decline-and-leave.md) | **Recht auf Absage und Verlassen.** Die Regel zu nennen genügt. | MUSS |
| [R13](rules/R13-outcome-record.md) | **Ergebnisprotokoll.** Ein kurzes schriftliches Ergebnis innerhalb von 2 Stunden, sonst hat das Meeting nie stattgefunden. | MUSS |
| [R14](rules/R14-recurring-meetings-expire.md) | **Wiederkehrende Meetings laufen ab** nach 30 Tagen, sofern sie nicht verlängert werden. | MUSS |
| [R15](rules/R15-extended-session.md) | **Verlängerte Sitzung.** Bis zu 60 Minuten, höchstens einmal pro Woche und Person. | KANN |
| [R16](rules/R16-emergency-override.md) | **Notfallausnahme.** Nur bei Ausfällen und Gefahren für die Sicherheit, und immer protokolliert. | KANN |

Jede Regel verweist auf ihre Begründung: warum sie funktioniert, was die Forschung sagt, welche
Vorteile sie bringt, wie man sie anwendet und Antworten auf häufige Einwände.

## Warum Sie ihm vertrauen können

Jede Regel nennt ihre Quellen und bewertet ihre Evidenz ehrlich. Keine der drei Kernregeln wurde von
der Forschung direkt getestet. Sie beruhen auf dem, was über Unterbrechungen, Aufmerksamkeit,
Tageszeit und Verspätung bekannt ist, und das sagen wir auf jeder Seite.

Wir führen außerdem populäre Produktivitätsbehauptungen auf, die wir bewusst *nicht* verwenden, weil
ihre Quellen sie nicht stützen, etwa die berühmten „23 Minuten, um sich wieder zu konzentrieren“.
Siehe [docs/evidence.md](docs/evidence.md).

## Einführen

**Als Team:** Füllen Sie die [Einführungserklärung](templates/adoption.md) aus, veröffentlichen Sie
sie und folgen Sie dem [Einführungsleitfaden](docs/adoption-guide.md). Sagen Sie dann:

> Wir folgen dem [Focus First Protocol v1.0](https://github.com/matiaz/focus-first-protocol/blob/main/de/SPEC.md).

**Als Einzelperson:** Schützen Sie Ihren Morgenblock, bitten Sie um Briefings und verschicken Sie
Ergebnisprotokolle. Der [Einführungsleitfaden](docs/adoption-guide.md#als-einzelperson) zeigt, wie.

**Vorlagen:** [Meeting-Briefing](templates/meeting-brief.md) ·
[Ergebnisprotokoll](templates/outcome-record.md) · [Einführungserklärung](templates/adoption.md)

## Aufbau des Repositorys

```
SPEC.md            Das normative Protokoll: Regeln, Begriffe, Konformität, Versionierung
rules/             Eine Seite pro Regel: warum sie funktioniert, Evidenz, Vorteile, Anwendung
templates/         Meeting-Briefing, Ergebnisprotokoll, Einführungserklärung
docs/evidence.md   Alle Quellen und die Behauptungen, die wir bewusst nicht verwenden
docs/adoption-guide.md   Einführung im Team oder als Einzelperson
```

## Mitwirken

Verbesserungen sind willkommen, besonders bei der Evidenz: neue Studien, bessere Quellen oder
Korrekturen. Siehe [CONTRIBUTING.md](../CONTRIBUTING.md).

## Lizenz

[CC BY 4.0](../LICENSE). Verwenden, bearbeiten und übersetzen Sie es, auch kommerziell, solange Sie
das Focus First Protocol nennen und auf dieses Repository verlinken.
