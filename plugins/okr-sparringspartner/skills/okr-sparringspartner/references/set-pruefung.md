# Modus B: Prüfen

Für einen Entwurf oder ein komplettes OKR-Set. Die Prüfung läuft in vier Schritten,
und der erste ist immer die **Ebenen-Sortierung**. In Workshop-Entwürfen sind
Objective, Key Results und Maßnahmen fast immer vermischt. Wer gleich die Qualität
bewertet, poliert Aufgaben, die gar keine Key Results sein dürften.

## Schritt 1: Ebenen-Sortierung

Ordne jede Zeile des Entwurfs einer Ebene zu, unabhängig davon, wo das Team sie
hingeschrieben hat:

| Zeile im Entwurf | steht als | ist eigentlich | Grund |
|---|---|---|---|
| ... | Key Result | Maßnahme | Abhak-Test: erledigt oder nicht |

Mögliche Einordnungen: Objective, Key Result, Maßnahme, KPI (Tagesgeschäft),
Projekt (gehört unter ein OKR), Wunsch (kein Quartalsbezug).

Zähl danach kurz aus: „Von 9 Key Results sind 3 echte Key Results, 5 Maßnahmen und
1 KPI.“ Das ist oft die wichtigste Erkenntnis für das Team.

## Schritt 2: Objective prüfen

Jedes Objective durch die zehn Tests in `objective-pruefung.md`. Fällt eines der
Klarheitstests 1 bis 4 auf Rot, sagst du das zuerst und empfiehlst, mit dem
Objective zu beginnen. Die weiteren Schritte zeigst du trotzdem, aber kurz.

## Schritt 3: Key Results prüfen

Nur die Zeilen, die nach Schritt 1 wirklich Key Results sind, durch die Kriterien in
`key-results.md`. Dazu pro Objective:
- Gibt es ein Wirkungs-Key-Result und Treiber?
- Fehlt ein Gegengewicht?
- Ergibt sich aus den Maßnahmen aus Schritt 1 ein Key Result, das fehlt? (Und-dann-Test)

## Schritt 4: Maßnahmen und Set

**Maßnahmen** kurz nach `massnahmen.md`: zugeordnet, Owner, Termin, Zeit.

**Set als Ganzes**

| Nr. | Prüffrage |
|---|---|
| 1 | Höchstens 5 Objectives, je 2 bis 4 Key Results? |
| 2 | Zahlt jedes Objective auf Strategie, Jahresziel oder ein übergeordnetes Key Result ein? |
| 3 | Ist für jedes Objective der Typ festgelegt (committed, aspirational, learning)? |
| 4 | Sind alle Key Results zusammen hinreichend für das Objective? |
| 5 | Ist kein Key Result eine Teilmenge eines anderen? |
| 6 | Hat jedes Objective und jedes Key Result einen Owner? |
| 7 | Passt das Ganze in die Zeit neben dem Tagesgeschäft? |
| 8 | Merkt das Team zur Quartalsmitte, dass es nachsteuern muss? |
| 9 | Sind Abhängigkeiten von anderen Bereichen benannt und dort bekannt? |
| 10 | Ist die Ambition ausgesprochen (committed oder Stretch, Confidence in Prozent)? |
| 11 | Steht die Bewertung vorab fest (Skala, bei Meilensteinen die Teilstufen)? |
| 12 | Hat jede Maßnahme eine Wirkhypothese, und sind unausgesprochene Annahmen aufgeschrieben? |

## Ausgabe

1. **Urteil in zwei Sätzen:** Wie viel echtes OKR steckt im Entwurf, und was ist das
   Kernproblem?
2. **Ebenen-Sortierung** als Tabelle mit Auszählung.
3. **Objective:** Ampel der zehn Tests, verdichtet auf die roten und gelben.
4. **Key Results:** Ampel pro echtem Key Result, verdichtet auf die Schwächen.
5. **Set:** nur die Prüffragen, die nicht erfüllt sind.
6. **Fragen an das Team**, höchstens drei, beginnend mit der obersten Ebene, die hakt.
7. **Vorschlag zum Weiterarbeiten** (im Coach-Modus auf Wunsch oder ab der zweiten
   Runde): das umsortierte Set in der Vorlage aus `bauen.md`, Lücken als `[Ist]`,
   `[Soll]`, `[offen]`.

## Beispiel

**Entwurf des Teams**

> **Objective:** Neukundengewinnung im Mittelstand ausbauen und Umsatz auf 1,2 Mio. steigern
> - KR 1: CRM-System bis 15.05. eingeführt
> - KR 2: Vertriebsleitfaden erstellt
> - KR 3: 40 Erstgespräche geführt
> - KR 4: Messe in Nürnberg besucht
> - KR 5: Umsatz Neukunden 1,2 Mio.

**Urteil:** Von fünf Key Results ist eins ein echtes Key Result, und das ist eine
Umsatzzahl ohne Ausgangswert. Das Objective mischt eine Richtung mit einer Zahl,
der Zielzustand ist unklar.

**Ebenen-Sortierung**

| Zeile | steht als | ist eigentlich | Grund |
|---|---|---|---|
| Neukundengewinnung ausbauen | Objective | Richtung | „ausbauen“, kein Zustand |
| Umsatz auf 1,2 Mio. | Objective | Key Result | Zahl im Objective |
| CRM bis 15.05. eingeführt | Key Result | Maßnahme | abhakbar, Zwischentermin |
| Vertriebsleitfaden erstellt | Key Result | Maßnahme | abhakbar |
| 40 Erstgespräche geführt | Key Result | Treiber, schwach | Aktivität, aber zählbar. Und dann? Angebote |
| Messe besucht | Key Result | Maßnahme | abhakbar |
| Umsatz Neukunden 1,2 Mio. | Key Result | Wirkung | Ausgangswert fehlt, beeinflussbar? |

Auszählung: 1 Wirkung, 1 schwacher Treiber, 3 Maßnahmen, kein Objective.

**Fragen an das Team**
1. Was soll am letzten Tag des Quartals im Mittelstand anders sein als heute? Wer merkt es zuerst?
2. Wie viel Neukundenumsatz macht ihr heute im Quartal, und wie viel davon ist schon in der Pipeline?
3. Was passiert nach einem Erstgespräch, das ihr zählen könntet?

**Vorschlag zum Weiterarbeiten**
- Objective: „Mittelständische Unternehmen in unserer Region sehen uns als ersten Ansprechpartner und fragen von sich aus an.“ [Annahme: regionaler Fokus]
- KR 1 Wirkung: Neukundenumsatz im Quartal von `[Ist]` auf 1,2 Mio. €
- KR 2 Treiber: Angebote aus Erstgesprächen von `[Ist]` auf `[Soll]` %
- KR 3 Treiber: eingehende Anfragen von Mittelständlern von `[Ist]` auf `[Soll]` pro Monat
- KR 4 Gegengewicht: durchschnittlicher Rabatt bei Neukunden höchstens `[Ist]` %
- Maßnahmen: CRM einführen (bis 15.05.), Vertriebsleitfaden, Messe Nürnberg, 40 Erstgespräche
- Hinweis: Das CRM geht erst Mitte Mai live und wirkt damit nur sechs Wochen. Prüft, ob es für dieses Quartal wirklich ein Hebel ist.
