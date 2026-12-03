# R16. Notfallausnahme

> In einem echten Notfall (ein Ausfall oder Sicherheitsvorfall, der Nutzende betrifft, oder eine
> Gefahr für die Sicherheit oder Gesundheit eines Menschen) können die Personen, die ihn bearbeiten,
> die Zeitregeln aussetzen. Jede Ausnahme wird protokolliert und monatlich überprüft.

**Stufe:** KANN · **Evidenz:** Gestaltungsentscheidung · [Spezifikation](../SPEC.md#r16-notfallausnahme--kann)

## Warum es sie gibt

Strenge Regeln ohne Notausgang zerbrechen an der ersten echten Krise. Dann kommen die Menschen zu
dem Schluss, dass die Regeln nie ernst gemeint waren, und hören auf, sie zu befolgen. Eine enge,
ausdrückliche Ausnahme lässt das Protokoll Notfälle unbeschadet überstehen.

Die Definition ist bewusst eng. "Der Kunde ist verärgert" oder "die Deadline hat sich verschoben"
ist kein Notfall; das sind Planungsprobleme, und sie laufen über die normalen Regeln. Nur zwei Dinge
zählen: Nutzende oder Kundschaft sind von einem Ausfall oder einem Sicherheitsvorfall betroffen,
oder die Sicherheit oder Gesundheit eines Menschen ist in Gefahr.

## Was ausgesetzt werden kann

| Während eines Notfalls ausgesetzt | Gilt weiterhin |
|---|---|
| R1 Morgenblock, R2 15-Minuten-Grenze, R3 Fünf-Minuten-Regel, R4 schriftlich zuerst, R5 Briefing, R6 Begrenzung der Teilnehmenden, R7 Buchung am selben Tag, R8 Fenster, R9 meetingfreier Tag, R15 Grenzen der verlängerten Sitzung | R10 Status wird schriftlich geteilt, R11 Kameras aus, R12 Recht zu gehen, sobald Sie nicht mehr gebraucht werden, R13 Ergebnisprotokoll, R14 Ablauf wiederkehrender Meetings |

Das Ergebnisprotokoll gilt weiterhin. Nach einem Vorfall wird es zum Ausgangspunkt für die
Nachbesprechung des Vorfalls.

## Evidenz

Es wird keine beansprucht. Diese Regel gibt es, damit der Rest des Protokolls glaubwürdig bleibt.

## So wenden Sie die Regel an

1. Wer den Notfall ausruft, veröffentlicht ihn im gemeinsamen Ausnahmeprotokoll:

   ```
   AUSNAHME (R16) · <JJJJ-MM-TT HH:MM> · @wer
   Notfall:     <Ausfall / Sicherheitsvorfall / Gefahr für Personen>, <eine Zeile>
   Ausgesetzt:  <Regeln>
   ```

2. Wenn der Notfall vorbei ist, veröffentlichen Sie die Endzeit und das Ergebnisprotokoll.
3. Einmal im Monat überprüft das Team das Protokoll. Häufige Ausnahmen weisen auf ein Planungs- oder
   Zuverlässigkeitsproblem hin, das es wert ist, behoben zu werden. Sie sind kein Grund, das
   Protokoll aufzugeben.
