# Vorlage für das Ergebnisprotokoll

Erforderlich nach [R13](../rules/R13-outcome-record.md). Veröffentlichen Sie es innerhalb von 2 Stunden
nach dem Meeting in einem gemeinsamen Kanal.

```
PROTOKOLL · <Thema> · <JJJJ-MM-TT> · <Minuten> · <Teilnehmende>

Entscheidung:  <eine Zeile, oder „Keine: <Grund>“>
Details:       - <höchstens 3 Stichpunkte mit dem Kontext, der zum Handeln nötig ist>
Aufgaben:      - <Aufgabe> · @verantwortlich · fällig <Datum>
Blocker:       - <was blockiert ist> · @wer entblockt · benötigt bis <Datum>
```

## Regeln

- Unter 150 Wörtern.
- Schreiben Sie „Keine“ in einen leeren Abschnitt; entfernen Sie den Abschnitt nie.
- Jede Aufgabe hat **eine** verantwortliche Person (eine Person, nie ein Team) und **ein** Datum (nie
  „so bald wie möglich“).
- Jeder Blocker nennt die Person, die ihn auflösen kann.
- Veröffentlichen Sie es in einem gemeinsamen Kanal, nie in einer Direktnachricht, und verlinken Sie
  es im ursprünglichen Thread.

## Beispiel

```
PROTOKOLL · Zahlungswiederholungen · 2026-12-04 · 15 Min. · @ana @luis @marta

Entscheidung:  3 automatische Wiederholungen über 7 Tage (Tag 1, 3, 7), danach E-Mail an die Kundin oder den Kunden.
Details:       - Gilt nur für Verlängerungen, nicht für Erstkäufe
               - Konten bleiben während des Wiederholungszeitraums aktiv
Aufgaben:      - Wiederholungsplan beim Zahlungsanbieter konfigurieren · @luis · fällig 2026-12-09
               - Text der E-Mail zu fehlgeschlagenen Zahlungen aktualisieren · @marta · fällig 2026-12-08
Blocker:       - Zugang zur Sandbox des Anbieters zum Testen · @ana · benötigt bis 2026-12-05
```
