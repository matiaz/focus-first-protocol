# Focus First Protocol: Spezifikation

| | |
|---|---|
| Version | 1.0.1 |
| Status | Veröffentlicht |
| Datum | 2026-12-03 |
| Lizenz | [CC BY 4.0](../LICENSE) |

> Dies ist eine Übersetzung. Maßgeblich ist die englische Fassung; bei Abweichungen gilt der englische Text.

## 1. Zweck

Das Focus First Protocol (FFP) ist ein Regelwerk für Meetings. Es macht konzentrierte Arbeit zum
Normalfall und Meetings zur Ausnahme. Wenn sich Menschen doch treffen, ist das Meeting kurz, beginnt
pünktlich, hat einen schriftlichen Zweck und endet mit einem schriftlichen Ergebnis.

Das Protokoll beruht auf einer Idee: **Jede Person beginnt den Tag mit einem ununterbrochenen
Arbeitsblock, der bis zur Mittagspause dauert.** Jede andere Regel schützt diesen Block oder hält die
verbleibenden Meetings so klein, dass sie in den Nachmittag passen.

## 2. Konventionen

Die Schlüsselwörter MUSS, DARF NICHT, SOLLTE, SOLLTE NICHT und KANN werden wie in
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) und [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)
beschrieben verwendet, wenn und nur wenn sie in Großbuchstaben erscheinen.

Der englische Text ist maßgeblich. Übersetzungen werden zur Erleichterung bereitgestellt; bei
Abweichungen gilt der englische Text.

Jede Regel verweist auf eine Seite, die erklärt, warum es sie gibt, was die Evidenz sagt und wie man
sie anwendet. Die Evidenzstufen sind in [Abschnitt 8](#8-evidenzstufen) definiert.

## 3. Geltungsbereich

Das Protokoll regelt **interne Meetings**: Meetings, bei denen alle Teilnehmenden dem Team oder der
Organisation angehören, die das Protokoll einführt.

- Externe Meetings (Kundschaft, Partner, Lieferanten, Bewerbende) liegen außerhalb des
  Geltungsbereichs. Wer das Protokoll einführt, SOLLTE R1 auf sie anwenden, wo immer er oder sie die
  Uhrzeit bestimmt.
- Gesellige Treffen, bei denen es nicht um Arbeit geht (Mittagessen, Feiern), liegen außerhalb des
  Geltungsbereichs.

## 4. Begriffe

- **Meeting**: jedes synchrone Gespräch über Arbeit zwischen zwei oder mehr Personen, geplant oder
  nicht, persönlich, per Telefon oder per Video.
- **Spontaner Anruf**: ein Meeting, das ohne Kalendereinladung beginnt.
- **Organisator(in)**: die Person, die das Meeting bucht. Die Organisatorin oder der Organisator ist
  auch Teilnehmende(r).
- **Teilnehmende(r)**: alle, die zu einem Meeting eingeladen sind. Alle Teilnehmenden sind
  erforderlich; optionale Teilnehmende gibt es nicht.
- **Mittagszeit**: die Zeit, die jede Person für ihre Mittagspause angibt. Ist keine angegeben, gilt
  12:00 bis 13:00 in der lokalen Zeitzone der Person.
- **Morgenblock**: die Zeit vom Beginn des Arbeitstags einer Person bis zum Ende ihrer Mittagszeit.
- **Briefing**: das schriftliche Dokument, das ein Meeting begründet ([Vorlage](templates/meeting-brief.md)).
- **Ergebnisprotokoll**: das schriftliche Ergebnis eines Meetings ([Vorlage](templates/outcome-record.md)).
- **Gemeinsamer Kanal**: ein schriftlicher Ort, den das ganze Team lesen kann, etwa ein Team-Chat-Kanal,
  ein gemeinsames Dokument oder ein Ticket. Eine Direktnachricht ist kein gemeinsamer Kanal.
- **Schriftlicher Austausch**: eine Nachricht und ihre Antwort.
- **Notfall**: wie in R16 definiert.

## 5. Regeln

### R1. Morgenblock · MUSS

1. Ein Meeting DARF NICHT vor dem Ende der Mittagszeit einer oder eines Teilnehmenden geplant,
   angefragt oder abgehalten werden.
2. Jede Person MUSS ihre Mittagszeit dort angeben, wo Kolleginnen und Kollegen sie sehen können, etwa
   in den Arbeitszeiten ihres Kalenders.
3. Jede Person KANN ihren Arbeitstag beginnen, wann sie will. Ihr Morgenblock beginnt damit.
4. Über Zeitzonen hinweg KANN ein Meeting nur dort angesetzt werden, wo der Morgenblock aller
   Teilnehmenden geendet hat und der Arbeitstag keiner bzw. keines Teilnehmenden geendet hat.

Warum: [rules/R01-morning-block.md](rules/R01-morning-block.md)

### R2. Fünfzehn-Minuten-Grenze · MUSS

1. Ein Meeting MUSS für höchstens 15 Minuten gebucht werden.
2. Ein Meeting MUSS zur gebuchten Zeit enden, ob es fertig ist oder nicht. Offene Themen werden
   schriftlich fortgesetzt.
3. Nur eine verlängerte Sitzung (R15) darf länger dauern.

Warum: [rules/R02-fifteen-minute-cap.md](rules/R02-fifteen-minute-cap.md)

### R3. Fünf-Minuten-Regel · MUSS

1. Ein Meeting beginnt zur gebuchten Zeit. Niemand wartet auf Teilnehmende, die zu spät kommen.
2. Ist eine Teilnehmerin oder ein Teilnehmer, einschließlich der Organisatorin oder des Organisators,
   5 Minuten nach Beginn nicht beigetreten, wird das Meeting abgesagt.
3. Ein abgesagtes Meeting DARF NICHT neu angesetzt werden. Das Thema wird schriftlich fortgesetzt: Die
   Organisatorin oder der Organisator MUSS das Briefing innerhalb von 2 Stunden in einem gemeinsamen
   Kanal veröffentlichen, und die Entscheidung fällt dort.

Warum: [rules/R03-five-minute-rule.md](rules/R03-five-minute-rule.md)

### R4. Schriftlich zuerst · MUSS

1. Jedes Thema MUSS schriftlich beginnen, in einem gemeinsamen Kanal.
2. Ein Meeting KANN nur gebucht werden, wenn:
   1. drei schriftliche Austausche das Thema nicht geklärt haben, oder
   2. das Thema heikel und persönlich ist (Feedback, Konflikt, Wohlbefinden) und es den beteiligten
      Personen schaden würde, es aufzuschreiben.

Warum: [rules/R04-async-first.md](rules/R04-async-first.md)

### R5. Kein Briefing, kein Meeting · MUSS

1. Jede Meeting-Einladung MUSS in einem Satz die Entscheidung nennen, die das Meeting treffen wird, und
   MUSS auf ein Briefing verlinken.
2. Ein Briefing MUSS auf eine Seite passen und der [Briefing-Vorlage](templates/meeting-brief.md)
   folgen.
3. Die Teilnehmenden MÜSSEN das Briefing vor dem Meeting lesen. Meeting-Zeit dient dem Entscheiden,
   nicht dem Präsentieren.

Warum: [rules/R05-no-brief-no-meeting.md](rules/R05-no-brief-no-meeting.md)

### R6. Höchstens fünf Teilnehmende · MUSS

1. Ein Meeting DARF NICHT mehr als 5 Teilnehmende haben, die Organisatorin oder den Organisator
   eingeschlossen.
2. Das Briefing MUSS genau eine entscheidende Person benennen und für alle anderen Teilnehmenden
   angeben, warum sie gebraucht werden.
3. Personen, die nur das Ergebnis kennen müssen, DÜRFEN NICHT eingeladen werden. Sie lesen das
   Ergebnisprotokoll.

Warum: [rules/R06-five-attendees.md](rules/R06-five-attendees.md)

### R7. Keine Buchung am selben Tag · MUSS

1. Ein Meeting MUSS vor dem Ende des vorherigen Arbeitstags aller Teilnehmenden gebucht werden.
2. Ein spontaner Anruf DARF NICHT ohne die schriftliche Zustimmung aller Beteiligten beginnen. Keine
   Antwort bedeutet Nein. Ein spontaner Anruf mit Zustimmung ist nur von Ziffer 1 ausgenommen; alle
   anderen Regeln gelten für ihn.

Warum: [rules/R07-no-same-day-booking.md](rules/R07-no-same-day-booking.md)

### R8. Nachmittagsfenster · SOLLTE

1. Jedes Team SOLLTE ein tägliches Meeting-Fenster nach dem Morgenblock festlegen, etwa 14:00 bis
   16:00.
2. Meetings SOLLTEN direkt hintereinander innerhalb des Fensters liegen, in 20-Minuten-Slots:
   15 Minuten Meeting und 5 Minuten Pause, beginnend um :00, :20 und :40.
3. Die Zeit außerhalb des Fensters SOLLTE als Fokuszeit behandelt werden.

Warum: [rules/R08-afternoon-window.md](rules/R08-afternoon-window.md)

### R9. Meetingfreier Tag · SOLLTE

1. Jedes Team SOLLTE mindestens einen vollen Arbeitstag pro Woche ohne Meetings festlegen,
   verlängerte Sitzungen eingeschlossen.
2. Ein Team KANN bis zu drei festlegen.

Warum: [rules/R09-meeting-free-day.md](rules/R09-meeting-free-day.md)

### R10. Status wird schriftlich geteilt · MUSS

1. Statusmeldungen, Fortschrittsberichte und Ankündigungen MÜSSEN schriftlich geteilt werden, nie in
   einem Meeting. Das gilt auch für tägliche Stand-ups.

Warum: [rules/R10-status-is-written.md](rules/R10-status-is-written.md)

### R11. Kameras standardmäßig aus · MUSS

1. Kameras MÜSSEN standardmäßig aus sein.
2. Teilnehmende KÖNNEN ihre Kamera einschalten, weil sie es möchten oder weil das Meeting es
   erfordert, etwa um einen physischen Gegenstand oder ein Whiteboard zu zeigen.
3. Teilnehmende DÜRFEN NICHT von jemandem verlangen oder erwarten, die Kamera einzuschalten.

Warum: [rules/R11-cameras-off.md](rules/R11-cameras-off.md)

### R12. Recht auf Absage und Verlassen · MUSS

1. Alle KÖNNEN eine Einladung ablehnen, die gegen eine MUSS-Regel dieses Protokolls verstößt. Die
   Regel zu nennen ist die ganze nötige Begründung, etwa „Abgelehnt: R5“.
2. Teilnehmende KÖNNEN ein Meeting verlassen, sobald sie nichts mehr beitragen.
3. Ablehnen oder Verlassen nach dieser Regel DARF NICHT gegen jemanden verwendet werden.

Warum: [rules/R12-right-to-decline-and-leave.md](rules/R12-right-to-decline-and-leave.md)

### R13. Ergebnisprotokoll · MUSS

1. Jedes Meeting, das stattfindet, MUSS ein Ergebnisprotokoll hervorbringen, das innerhalb von
   2 Stunden nach seinem Ende in einem gemeinsamen Kanal veröffentlicht wird.
2. Die Organisatorin oder der Organisator schreibt es, sofern sie oder er zu Beginn des Meetings nicht
   jemand anderen benennt.
3. Es MUSS der [Vorlage für das Ergebnisprotokoll](templates/outcome-record.md) folgen: unter
   150 Wörtern, ein leerer Abschnitt lautet „Keine“, und jede Aufgabe hat eine verantwortliche Person
   und ein Fälligkeitsdatum.
4. Ein Meeting ohne Ergebnisprotokoll wird behandelt, als hätte es nie stattgefunden: Keine seiner
   Entscheidungen ist verbindlich.

Warum: [rules/R13-outcome-record.md](rules/R13-outcome-record.md)

### R14. Wiederkehrende Meetings laufen ab · MUSS

1. Jedes wiederkehrende Meeting MUSS spätestens 30 Tage nach seinem Beginn oder seiner letzten
   Verlängerung enden.
2. Eine Verlängerung erfordert ein neues Briefing, das erklärt, warum das Meeting noch gebraucht wird.
   Teilnehmende KÖNNEN es nach R12 ablehnen.

Warum: [rules/R14-recurring-meetings-expire.md](rules/R14-recurring-meetings-expire.md)

### R15. Verlängerte Sitzung · KANN

1. Ein Meeting KANN länger dauern, als R2 erlaubt, bis zu 60 Minuten, als verlängerte Sitzung.
2. Eine verlängerte Sitzung MUSS in ihrer Einladung als solche gekennzeichnet sein, MUSS ein Briefing
   haben und DARF NICHT an einem meetingfreien Tag stattfinden.
3. Jede Person KANN höchstens an einer verlängerten Sitzung pro Woche teilnehmen.
4. Alle anderen Regeln gelten für sie.

Warum: [rules/R15-extended-session.md](rules/R15-extended-session.md)

### R16. Notfallausnahme · KANN

1. Ein Notfall ist entweder:
   1. ein Produktionsausfall oder Sicherheitsvorfall, der Nutzerinnen und Nutzer oder Kundschaft
      betrifft, oder
   2. eine Gefahr für die Sicherheit oder Gesundheit eines Menschen.
   
   Nichts anderes ist ein Notfall.
2. Während eines Notfalls KÖNNEN die Personen, die daran arbeiten, R1 bis R9 und R15 aussetzen.
3. Jede Ausnahme MUSS in einem gemeinsamen Kanal protokolliert werden: wer, wann, welche Regeln und
   warum.
4. Das Team SOLLTE sein Ausnahmeprotokoll jeden Monat überprüfen.

Warum: [rules/R16-emergency-override.md](rules/R16-emergency-override.md)

## 6. Konformität und Einführung

1. Ein Team oder eine Organisation ist konform mit FFP v1.0, wenn es oder sie jede MUSS-Regel anwendet.
2. Ein Team KANN jede Regel anpassen, indem es die Anpassung und ihre Begründung in einer
   [Einführungserklärung](templates/adoption.md) veröffentlicht. Es erklärt dann „Wir folgen FFP v1.0
   mit Anpassungen“ und verlinkt die Erklärung.
3. Wenn ein Team das Protokoll einführt, SOLLTE es alle bestehenden wiederkehrenden Meetings absagen,
   zwei Wochen warten und nur die noch benötigten neu buchen, nach diesen Regeln.
4. Eine Einzelperson KANN das Protokoll für den eigenen Kalender einführen, auch wenn ihr Team es nicht
   getan hat.
5. Der Referenzwortlaut ist: „Wir folgen dem Focus First Protocol v1.0“, mit einem Link auf dieses
   Dokument.

## 7. Versionierung

Versionen werden als `MAJOR.MINOR.PATCH` nummeriert. Teams zitieren `MAJOR.MINOR` (zum Beispiel
„FFP v1.0“), weil nur diese Nummern die Regeln ändern.

- **MAJOR** steigt, wenn eine Regel entfernt wird oder sich ihre Bedeutung so ändert, dass eine
  bestehende Einführung brechen kann (zum Beispiel wird aus einem SOLLTE ein MUSS, oder ein Grenzwert
  ändert sich).
- **MINOR** steigt bei neuen SOLLTE- oder KANN-Regeln, Klarstellungen, die die Bedeutung beibehalten,
  und Aktualisierungen der Evidenz.
- **PATCH** steigt bei Änderungen, die keine Regel berühren: Übersetzungen, Tippfehlerkorrekturen und
  defekte Links.
- Jede Version wird im Repository getaggt (zum Beispiel `v1.0.1`) und als Release mit ihrem
  Changelog-Eintrag veröffentlicht.
- Regelnummern werden nie wiederverwendet. Eine entfernte Regel behält ihre Nummer und wird als
  zurückgezogen markiert.

## 8. Evidenzstufen

Jede Regelseite bewertet ihre Evidenz. Die Stufen sind bewusst vorsichtig gewählt.

| Stufe | Bedeutung |
|---|---|
| Mittel | Begutachtete Forschung oder Forschung mit großen Stichproben stützt die Wirkung der Regel, aber niemand hat die Regel selbst getestet. |
| Indirekt | Forschung stützt den Mechanismus, auf dem die Regel beruht. Die Regel wurde nicht getestet. |
| Praxis | Unternehmen dokumentieren, dass sie sie mit guten Ergebnissen nutzen, aber es gibt keine kontrollierten Daten. |
| Schwach | Beruht auf einer Faustregel oder auf kleinen oder vom Anbieter durchgeführten Studien. |
| Gestaltungsentscheidung | Es wird keine Evidenz beansprucht. Die Regel existiert, damit die anderen Regeln funktionieren. |

Keine Regel in v1.0 ist als „Stark“ eingestuft, weil keine direkt getestet wurde. Siehe
[docs/evidence.md](docs/evidence.md) für alle Quellen und die Liste populärer Behauptungen, die wir
bewusst nicht verwenden.
