# Vorlage für das Meeting-Briefing

Erforderlich nach [R5](../rules/R05-no-brief-no-meeting.md). Höchstens eine Seite. Verlinken Sie es in
der Einladung und setzen Sie die Zeile „Benötigte Entscheidung“ in die Einladung selbst.

```
BRIEFING · <Thema> · <JJJJ-MM-TT HH:MM> · 15 Min.

Benötigte Entscheidung:  <eine Frage, die in einer Entscheidung endet>
Entscheidet:             @name
Teilnehmende:            @name (warum benötigt), @name (warum benötigt)   ← höchstens 5, entscheidende Person eingeschlossen
Kontext:                 - <höchstens 5 Stichpunkte, die zum Entscheiden nötig sind>
Optionen:                1. <Option> 2. <Option>
Empfehlung:              <Option und Begründung, oder „Keine“>
Bisher schriftlich:      <Link zum Thread, in dem das Thema begann (R4)>
```

## Beispiel

```
BRIEFING · Zahlungswiederholungen · 2026-12-04 14:20 · 15 Min.

Benötigte Entscheidung:  Wiederholen wir fehlgeschlagene Kartenzahlungen automatisch, und wie oft?
Entscheidet:             @ana
Teilnehmende:            @luis (verantwortet den Abrechnungsdienst), @marta (Daten zum Support-Aufkommen)
Kontext:                 - 4% der Verlängerungen scheitern beim ersten Belastungsversuch
                         - Der Support bearbeitet ~120 Tickets zu fehlgeschlagenen Zahlungen pro Monat
                         - Unser Zahlungsanbieter unterstützt geplante Wiederholungen ohne Zusatzkosten
Optionen:                1. Keine Wiederholungen (heute)  2. 3 Wiederholungen über 7 Tage  3. 5 Wiederholungen über 14 Tage
Empfehlung:              2: holt die meisten Fehlschläge zurück, ohne Konten zwei Wochen offen zu halten
Bisher schriftlich:      #billing-Thread, 2026-12-02
```
