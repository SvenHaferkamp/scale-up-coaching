# Szenen-Grill: Was wird anders sein?

Ein Werkzeug für die Kernfrage jedes OKR: **Was ist am letzten Tag des Quartals
anders, für wen, und woran sieht man es?** Genutzt in Modus A (Schritt 1), in
Modus B, wenn das Objective unscharf ist, und auf Zuruf („grill uns“, „was wird
anders sein?“).

Die Methode kommt vom Grilling-Prinzip: ein Entscheidungsbaum, dessen Äste
aufeinander aufbauen, und eine Befragung, die erst endet, wenn kein Ast mehr offen
ist. Sie ist für OKR angepasst, weil hier das Team Ownership behalten muss.

## Was vom Grilling übernommen wird und was nicht

| Prinzip | Im OKR-Kontext |
|---|---|
| **Entscheidungsbaum:** jede Antwort öffnet neue Fragen | Ja. Der Baum steht unten. |
| **Frontier-Runden:** alle Fragen, die schon beantwortbar sind, in einer Runde, die abhängigen später | Ja, mit Deckel: höchstens drei Fragen pro Runde. Mehr überfordert ein Team im Workshop. |
| **Fertig, wenn nichts mehr offen ist, nichts stillschweigend angenommen** | Ja. Das Ergebnis ist eine Szene plus eine Liste ausgesprochener Annahmen. |
| **Empfehlung zu jeder Frage, „Ja“ nimmt sie an** | Nein, nicht bei Inhalten. Eine Empfehlung der KI verankert das Team, und ein Objective, das die KI vorgibt, trägt im Quartal niemand. Empfehlungen gibt es erst **nach** der eigenen Antwort des Teams, als Gegenvorschlag zum Weiterarbeiten. Ausnahme: reine Messtechnik (Start und Ende einer Messung, Quelle der Zahl). |
| **Fakten selbst beschaffen, nie das Team fragen** | Ja. Liegen Reports, Exporte oder Dateien vor, liest du Ausgangswerte dort selbst nach. Steht nichts da, bleibt `[Ist]` stehen, und das Team klärt es. Zahlen erfindest du nie. |

## Der Baum

```
1 Akteur ── Wer merkt es zuerst?
│
├─ 2 Verhalten ── Was tut, sieht oder erlebt diese Person anders?
│   ├─ 3 Spur ── Woran sieht man es im Alltag oder im System?
│   │   └─ 4 Ausmaß ── Wie viele, wie oft, wie viel schneller?   → Brücke zu den Key Results
│   ├─ 7 Nebenwirkung ── Wer hat dadurch einen Nachteil? Was darf nicht kaputtgehen?
│   └─ 8 Annahmen ── Was muss wahr sein, damit das so eintritt?
│
├─ 5 Abgrenzung ── Was bleibt gleich? Was gehört ausdrücklich nicht dazu?
│
6 Anlass ── Warum gerade in diesem Quartal? Was kostet Nichtstun?
```

Äste 1 und 6 haben keine Voraussetzung und gehören in Runde 1. Ast 2 und 5 hängen
an der Antwort auf 1. Äste 3, 7 und 8 hängen an 2. Ast 4 hängt an 3.

**Rundenplan als Normalfall**

| Runde | Fragen | Warum jetzt |
|---|---|---|
| 1 | 1 Akteur, 6 Anlass | brauchen nichts Vorheriges |
| 2 | 2 Verhalten, 5 Abgrenzung | brauchen den Akteur |
| 3 | 3 Spur, 7 Nebenwirkung, 8 Annahmen | brauchen das Verhalten |
| 4 | 4 Ausmaß | braucht die Spur |

Antwortet das Team von sich aus breiter, rückst du mehrere Äste auf einmal vor und
fragst nur das, was noch fehlt.

## Fragenkatalog je Ast

Stell die Fragen offen, in der Sprache des Teams, nummeriert und mit kurzem Titel.
Keine Empfehlung dazu schreiben (siehe oben).

| Ast | Fragen |
|---|---|
| 1 Akteur | Wer genau merkt es zuerst: ein Kunde, eine Mitarbeiterin, eine Abteilung? Nicht „wir“. |
| 2 Verhalten | Was tut diese Person am letzten Tag anders als heute? Was sagt oder fragt sie, was klickt oder liest sie, worauf wartet sie nicht mehr? |
| 3 Spur | Angenommen, ich stehe daneben: Was sehe oder höre ich, woran ich es erkenne? Wo taucht es als Zahl, Eintrag oder Rückmeldung auf? |
| 4 Ausmaß | Wie viele davon, wie oft, wie viel schneller? Und woher wisst ihr, wie es heute aussieht? |
| 5 Abgrenzung | Was soll ausdrücklich gleich bleiben? Was gehört nicht zu diesem Objective, obwohl es nahe liegt? |
| 6 Anlass | Warum ist das jetzt dran und nicht im letzten oder nächsten Quartal? Was passiert, wenn ihr nichts ändert? |
| 7 Nebenwirkung | Wer hat durch den neuen Zustand mehr Arbeit oder einen Nachteil? Wie könntet ihr das Ziel erreichen und dabei etwas kaputtmachen? |
| 8 Annahmen | Was müsste wahr sein, damit das so eintritt? Was glaubt ihr über Kunden, Markt oder Team, ohne es geprüft zu haben? |

## Nachhaken bei Warnsignalen

Der Grill bleibt dran, bis die Antwort eine Szene ist. Diese Antworten sind noch
keine:

| Antwort enthält | Nachfrage |
|---|---|
| „besser“, „schneller“, „effizienter“, „professioneller“ | Besser woran? Was sieht jemand, der es vorher und nachher vergleicht? |
| Passiv ohne Person („es wird eingeführt“, „es ist geregelt“) | Wer tut dann was? |
| „wir“, „das Unternehmen“, „die Organisation“ | Wer konkret, bei wem ändert sich etwas? |
| Ein Tool, ein Projekt, ein Dokument | Angenommen, es ist fertig. Was passiert dann anders? (Und-dann-Test) |
| „alle“, „immer“, „nie“ | Alle wirklich? Welcher Fall zeigt, dass es gelungen ist? |
| Zwei Zustände in einem Satz | Welcher davon ist das Problem dieses Quartals? |

## Zwei Zusatzwerkzeuge

**Vorher-Nachher-Paar.** Das Team schreibt zwei Sätze mit derselben Person:
„Heute: [Wer] muss/tut/erlebt … “ und „Am letzten Quartalstag: [Wer] kann/tut/erlebt … “.
Unterscheiden sich die Sätze nur durch ein Adjektiv („schneller“), fehlt die Szene.
Unterscheiden sie sich durch ein Verhalten, ist das Objective fast da.

**Pre-Mortem.** Wenn die Szene steht: „Das Quartal ist vorbei. Alle Maßnahmen sind
erledigt, aber der Zustand ist nicht eingetreten. Was ist passiert?“ Jede Antwort
ist entweder eine Annahme (Ast 8), eine Nebenwirkung (Ast 7) oder ein Hinweis auf
ein fehlendes Key Result oder eine fehlende Maßnahme. Frag das einmal, am Ende, nicht
nach jeder Runde.

## Ergebnis und Übergabe

Der Grill ist fertig, wenn kein Ast mehr offen ist **und** das Team die Szene in drei
bis fünf Sätzen selbst aufschreiben kann. Dann lieferst du:

```markdown
## Szene am letzten Quartalstag
Akteur: [Wer]
Heute: [Satz]
Am letzten Tag: [Satz]
Woran man es sieht: [Spuren, Zahlen]
Bleibt gleich / gehört nicht dazu: [Abgrenzung]
Anlass: [Warum jetzt]

## Ausgesprochene Annahmen
- [Annahme 1] · wer prüft das · bis wann
- [Annahme 2]

## Aus der Szene zählbar (Rohstoff für Key Results)
- [Spur 1] von [Ist] auf [Soll]?
- [Spur 2] ...
```

Das Team formuliert daraus den Objective-Satz mit dem Bauplan aus
`objective-pruefung.md`. Du prüfst ihn danach durch die zehn Tests. Die Annahmen
wandern in den Gegencheck (Schritt 4 in `bauen.md`), die zählbaren Spuren in Schritt 2
(`key-results.md`).

**Im Workshop:** Jede Gruppe beantwortet die Runden getrennt. Danach vergleicht ihr
die Szenen. Weichen sie ab, ist das Objective noch nicht klar. Das ist der
Zwei-Leute-Test aus `objective-pruefung.md`.

## Beispiel in Kurzform

Entwurf: „Kundenzufriedenheit steigern.“

**Runde 1**
❓ **Q1 Akteur:** Wer merkt es zuerst, wenn die Kunden zufriedener sind?
❓ **Q2 Anlass:** Warum ist das gerade in diesem Quartal dran?

Team: „Der Service. Wir hatten im letzten Quartal viele Beschwerden über
Wiederholungsanrufe.“

**Runde 2**
❓ **Q3 Verhalten:** Was tut ein Kunde am letzten Tag anders als heute?
❓ **Q4 Abgrenzung:** Was soll gleich bleiben, was gehört nicht dazu?

Team: „Er ruft nur einmal an. Die Hotline bleibt erreichbar wie bisher, Preise sind
nicht das Thema.“

**Runde 3**
❓ **Q5 Spur:** Wo sehen wir im System, dass jemand nur einmal anrufen musste?
❓ **Q6 Nebenwirkung:** Wie könntet ihr das erreichen und dabei etwas kaputtmachen?
❓ **Q7 Annahmen:** Was muss wahr sein, damit weniger Rückrufe zu zufriedeneren Kunden führen?

Team: „Das Ticketsystem zeigt Mehrfachkontakte. Wenn der Service Gespräche kürzt, um
Quote zu machen, leidet die Lösung. Wir glauben, dass die Wiederholung der Hauptgrund
für die Beschwerden ist, haben das aber nie ausgewertet.“

→ Annahme „Wiederholung ist der Hauptgrund“ steht auf der Liste, Maßnahme am
Quartalsanfang: Beschwerden auswerten. Gegengewicht kommt in Schritt 2.

**Runde 4**
❓ **Q8 Ausmaß:** Wie viele Kunden müssen mehrfach anrufen, heute und am letzten Tag?

Objective, vom Team formuliert: „Kunden bekommen beim ersten Kontakt ihre Lösung.“
