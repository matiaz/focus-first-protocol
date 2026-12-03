# R13. Ergebnisprotokoll

> Jedes Meeting erzeugt ein kurzes schriftliches Ergebnisprotokoll, das innerhalb von 2 Stunden in
> einem gemeinsamen Kanal veröffentlicht wird. Ein Meeting ohne Protokoll hat nie stattgefunden.

**Stufe:** MUSS · **Evidenz:** Praxis · [Spezifikation](../SPEC.md#r13-ergebnisprotokoll--muss)

## Warum es funktioniert

Mündlich getroffene Entscheidungen verblassen schnell. Eine Woche später erinnern sich zwei
Teilnehmende an zwei verschiedene Ergebnisse, und die Menschen, die nicht eingeladen waren, wissen
nichts. Ein kurzes schriftliches Protokoll hält die Entscheidung fest, informiert alle Betroffenen
und macht aus vagen Absichten Aufgaben mit einer verantwortlichen Person und einem Datum.

Das Format ist bewusst streng:

- **Die Entscheidung** steht an erster Stelle, weil ein Meeting dazu da ist, zu entscheiden. Wenn
  dort immer wieder "Keine" steht, hätte dieses Meeting schriftlich stattfinden sollen.
- **Eine verantwortliche Person pro Aufgabe.** Wenn ein Team für eine Aufgabe verantwortlich ist,
  ist niemand verantwortlich.
- **Ein Datum, nie "so bald wie möglich".** Ein Datum lässt sich überprüfen; "so bald wie möglich"
  nicht.
- **Unter 150 Wörtern**, damit es in zwei Minuten geschrieben und in einer gelesen ist.

Klausel 4 ("ein Meeting ohne Protokoll hat nie stattgefunden") sorgt dafür, dass es tatsächlich
geschrieben wird.

## Was die Evidenz sagt

- **Konkrete Pläne werden erledigt.** Eine Metaanalyse von 94 Tests ergab, dass Pläne, die festlegen,
  wann, wo und wie etwas geschieht, die Zielerreichung verbessern, mit einer Effektstärke von
  d = 0.65 (Gollwitzer & Sheeran, 2006). Eine Aufgabe mit einer verantwortlichen Person und einem
  Datum ist genau so ein Plan.
  <https://www.socmot.uni-konstanz.de/publications/implementation-intentions-and-goal-achievement-meta-analysis-effects-and-processes>
- **37signals:** "Schreiben verfestigt, Chat löst auf." <https://37signals.com/how-we-communicate>
- **Handbuch von GitLab.** Meetings werden dokumentiert, damit Menschen, die nicht teilgenommen
  haben, folgen und beitragen können. <https://handbook.gitlab.com/handbook/company/culture/all-remote/meetings/>

**Grenzen.** Das Format ist unser eigenes. Die Evidenz stützt konkrete Pläne und schriftliche
Aufzeichnungen im Allgemeinen, nicht diese Vorlage.

## Vorteile

- Kein "Was haben wir eigentlich entschieden?" mehr.
- Menschen, die nicht eingeladen waren, bleiben informiert, was Meetings klein hält (R6).
- Aufgaben werden erledigt, weil jede eine verantwortliche Person und ein Datum hat.
- Mit der Zeit zeigt die Zeile "Entscheidung", welche Meetings wirklich nötig waren.

## So wenden Sie die Regel an

Nutzen Sie die [Vorlage für das Ergebnisprotokoll](../templates/outcome-record.md):

```
PROTOKOLL · <Thema> · <JJJJ-MM-TT> · <Minuten> · <Teilnehmende>

Entscheidung:  <eine Zeile oder "Keine: <Grund>">
Details:       - <höchstens 3 Stichpunkte mit dem Kontext, der zum Handeln nötig ist>
Aufgaben:      - <Aufgabe> · @verantwortlich · fällig <Datum>
Blocker:       - <was blockiert ist> · @wer entblockt · benötigt bis <Datum>
```

1. Die Organisatorin oder der Organisator schreibt es, sofern zu Beginn nicht jemand anderes benannt
   wird.
2. Veröffentlichen Sie es innerhalb von 2 Stunden im gemeinsamen Kanal. Nie in einer
   Direktnachricht.
3. Schreiben Sie "Keine" in leere Abschnitte, statt sie zu entfernen.
4. Verlinken Sie es in dem Thread, in dem das Thema begonnen hat (R4).

## Einwände

**"Das ist Bürokratie."** Es dauert zwei Minuten. Vergleichen Sie das mit einem zweiten Meeting,
in dem man sich zu erinnern versucht, was das erste entschieden hat.
