# Modus C: Quartalsreview und Rhythmus

Ziel: Das Team lernt, was gewirkt hat und was nicht, und schreibt damit bessere OKRs
fürs nächste Quartal. Der Score ist ein Lerninstrument, kein Urteil über Menschen.

## Grundregel vorab

Sag dem Team am Anfang: **Scores hängen nicht an Bonus, Gehalt, Beförderung oder
Beurteilung.** Sobald sie es tun, setzen sich Menschen niedrige Ziele und färben Zahlen
schön. Gibt es im Unternehmen eine solche Kopplung, nennst du das als Hinweis und
arbeitest trotzdem weiter.

## Rhythmus im Quartal

Ein OKR, das nur zum Start und zum Ende angeschaut wird, ist Dekoration. Dieser
Rhythmus hält es lebendig und deckt früh auf, wenn eine Maßnahme nicht wirkt.

| Takt | Dauer | Inhalt |
|---|---|---|
| **Wöchentlich** | 15 bis 30 Minuten | Pro Key Result: aktueller Wert, ehrliche Confidence (grün, gelb, rot), Status der Maßnahmen, Blocker. Keine Tiefenanalyse, Vertiefung danach in kleinem Kreis. |
| **Monatlich** | 60 Minuten | Zwischenscore je Key Result. Frage: Läuft der Treiber? Maßnahmen tauschen, ergänzen, streichen. |
| **Quartalsmitte** | im Monatstermin | Abgleich mit der Ebene darüber: Zahlt es noch ein? Haben sich Abhängigkeiten geändert? |
| **Quartalsende** | 90 bis 120 Minuten | Review nach den fünf Schritten unten. |

**Wechselregel für Maßnahmen:** Läuft eine Maßnahme seit drei Wochen und das Treiber
Key Result bewegt sich nicht, ist die Wirkhypothese zu prüfen (siehe `massnahmen.md`).
Tauschen ist erlaubt und erwünscht, Objective und Key Results bleiben stehen.

**Änderungen an Objective oder Key Result mitten im Quartal:** nur, wenn sich die
Welt wirklich geändert hat. Dann bleibt der alte Wortlaut sichtbar, die neue Fassung
steht daneben, markiert mit `[angepasst]`, dazu Datum und Grund in einem Satz. Still
umgeschriebene Ziele machen jeden Score wertlos.

## Die fünf Schritte des Reviews

### Schritt 1: Zahlen ziehen

Pro Key Result der Wert am Quartalsende, aus derselben Quelle und mit derselben
Messweise wie am Start. Fehlt ein Wert, steht dort `[Ist Ende]`. Nichts schätzen.

### Schritt 2: Score je Key Result

| Art | Berechnung |
|---|---|
| **Zahl von A auf B** | (Ende minus Start) geteilt durch (Soll minus Start). Beispiel NPS: Start 32, Soll 50, Ende 41 ergibt 9 geteilt durch 18 gleich 0,5. Bei fallenden Zielen (Rabatt, Durchlaufzeit) dreht sich die Richtung um. Unter 0 wird 0, über 1 wird 1, die Rohzahl bleibt daneben sichtbar. |
| **Meilenstein** | Nur mit Stufen, die **am Start** festgelegt wurden, zum Beispiel 0,3 Vorbereitung läuft, 0,5 Hälfte durch, 0,7 fast fertig, 1,0 erreicht. Stufen im Nachhinein zu bestimmen, ist verboten, sonst wird der Score zurechtgebogen. |
| **Binär** | 0 oder 1. Das ist der Grund, warum binäre Key Results selten sein sollen (`key-results.md`). |

**Objective-Score:** Zeig die Key-Result-Scores nebeneinander, nicht nur den Mittelwert.
Ein Mittelwert von 0,5 aus 1,0 und 0,0 erzählt etwas völlig anderes als zweimal 0,5.
Ist ein **Gegengewicht** gerissen, gilt das Objective nicht als erreicht, egal wie der
Mittelwert aussieht.

| Score | Ampel | Erwartung |
|---|---|---|
| 0 bis 0,3 | rot | kaum Bewegung |
| 0,4 bis 0,6 | gelb | Fortschritt, Ziel verfehlt |
| 0,7 bis 1,0 | grün | aspirational: 0,6 bis 0,7 ist ein guter Wert. Committed: 1,0 ist die Erwartung |

### Schritt 3: Maßnahmen gegen Zahlen

Das ist der wichtigste Schritt. Er trennt Ausführung von Wirkung.

| Maßnahmen umgesetzt? | Key Result bewegt? | Bedeutung | Folge |
|---|---|---|---|
| ja | ja | Der Hebel wirkt. | Behalten oder ausbauen. |
| ja | **nein** | **Die Wirkhypothese war falsch.** Das wertvollste Learning. | Welche Annahme war falsch? Anderen Hebel wählen. |
| nein | ja | Zufall oder ein anderer Treiber. | Ursache klären, bevor die Maßnahme das Lob bekommt. |
| nein | nein | Ausführungsproblem. | Zeit, Fokus oder Abhängigkeit prüfen (Schritt 4). |

Grundsatz: **Arbeit erledigt, Ergebnis verfehlt, zählt als verfehlt.** Das Team darf
stolz auf den Einsatz sein, der Score bleibt trotzdem ehrlich.

### Schritt 4: Kalibrieren

| Beobachtung | Mögliche Ursache | Frage |
|---|---|---|
| Fast alles 0,9 bis 1,0 bei Zielen, die ambitioniert sein sollten | Ziele zu niedrig, Sandbagging | Wie sicher waren wir am Start? Lag die Confidence über 80 %? Nächstes Quartal höher. |
| Fast alles unter 0,4 | Ausführung oder Zielsetzung | Waren die Maßnahmen umgesetzt (Schritt 3)? Wenn ja und die Zahl bewegt sich nicht: Hebel falsch. Wenn nein: Zeit, Fokus, Abhängigkeit. Wenn die Zahl sich bewegt, aber das Ziel unrealistisch war: Zielsetzung. |
| Committed unter 1,0 | Zusage nicht gehalten | Was genau ist dazwischengekommen? Was ändert ihr, damit die nächste Zusage hält? |
| Ein Key Result sehr gut, ein anderes sehr schlecht unter demselben Objective | Key Results hingen nicht zusammen | Messen beide wirklich denselben Zustand? |
| Zahl bewegt sich, aber das Objective fühlt sich nicht erreicht an | Key Results messen das Falsche | Welche Szene aus dem Grill ist nicht eingetreten? Was hätte man zählen müssen? |

Liegen Scores aus Vorquartalen vor, vergleich sie: Ist das Team in der Selbsteinschätzung
(Confidence am Start) über mehrere Quartale zu optimistisch oder zu vorsichtig?

### Schritt 5: Learnings und Übergang

**Fünf Fragen ans Team**
1. Was war am Objective unscharf? Hat die Szene vom Quartalsende gestimmt?
2. Welche Key Results haben das Richtige gemessen, welche nicht?
3. Welche Wirkhypothese hat sich bestätigt, welche nicht?
4. Was fehlte: Zeit, Daten, Abstimmung mit einem anderen Bereich?
5. Was machen wir weiter, was ändern wir, was lassen wir?

**Entscheidung pro Objective**

| Entscheidung | Wann | Folge fürs nächste Quartal |
|---|---|---|
| **Abschließen und Zustand halten** | Zustand ist erreicht und soll bleiben | Die Wirkungszahl wird KPI im Tagesgeschäft |
| **Fortsetzen** | Richtung stimmt, Zustand noch nicht da | Neues Objective mit dem Endwert als neuem Ausgangswert und anderen Maßnahmen |
| **Neu schneiden** | Objective war zu groß oder zu unscharf | Zurück in Modus A, Schritt 1, mit dem Szenen-Grill |
| **Streichen** | Anlass ist weggefallen | Begründung festhalten |

## Ausgabe

```markdown
## Quartalsreview · [Ebene] · Q[X] [JJJJ]

Gesamtbild in zwei Sätzen: [was lief, was nicht]

| Objective / Key Result | Typ | Start | Soll | Ende | Score | Ampel |
|---|---|---|---|---|---|---|
| O1: [Zustand] | committed | | | | [Ø, daneben die Einzelwerte] | |
| KR 1.1 | Wirkung | | | | | |
| KR 1.2 | Treiber | | | | | |

**Maßnahmen gegen Zahlen**
| Maßnahme | umgesetzt | KR bewegt | Bedeutung |
|---|---|---|---|

**Kalibrierung:** [Muster, falls erkennbar]

**Learnings**
- [bestätigte Hypothesen]
- [widerlegte Hypothesen]
- [fehlende Voraussetzungen]

**Entscheidung je Objective:** [abschließen / fortsetzen / neu schneiden / streichen]
**Ausgangspunkt fürs nächste Quartal:** [Endwerte als neue Ist-Werte]
```
