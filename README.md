# Scale-up Coaching Skills für Claude

Deutsche Skills für Führungsteams und Teams, die strategische Ziele in die Umsetzung
bringen wollen. Von Sven Haferkamp, Scale-up Coach.

## Was drin ist

| Skill | Wofür |
|---|---|
| `okr-sparringspartner` | OKRs entwickeln, schärfen und prüfen. Vom unklaren Ziel zum Objective mit klarem Zielzustand, zu Key Results, die Wirkung messen statt Aktivitäten zu zählen, und zu Maßnahmen, die sauber darunter stehen |

Stand 0.2.0: Bauen, Prüfen und Quartalsreview sind fertig, dazu der Szenen-Grill für die Frage „Was wird anders sein?“.

## OKR-Sparringspartner

Die häufigste Schwäche in OKRs ist ein Objective ohne klaren Zielzustand. Dann lassen sich
weder Key Results noch Maßnahmen gut steuern, und Aufgaben landen als Key Results.

Der Skill arbeitet in drei Ebenen, immer in dieser Reihenfolge:

1. **Objective:** Was ist am letzten Tag des Quartals anders, für wen, und was hat es gebracht?
2. **Key Results:** Woran messen wir das? Von A auf B, keine Aktivitäten.
3. **Maßnahmen:** Was tun wir dafür? Darf im Quartal wechseln.

Zwei Modi:
- **Bauen:** geführt mit Fragen, von der Idee oder Aufgabenliste bis zum fertigen OKR.
- **Prüfen:** Ein vorhandenes Set wird zuerst nach Ebenen sortiert, dann nach Qualität
  bewertet, mit Ampel, Fragen an das Team und Vorschlägen zum Weiterarbeiten.

Das Team behält das Ownership: Der Skill fragt zuerst und formuliert erst danach mit.

**So fängst du an:** Schreib zum Beispiel „Hilf uns, ein OKR für Q1 zu bauen“ oder
„Prüf unsere OKRs“ und füge euren Entwurf ein.

## Installation

### In Claude.ai (Browser oder Desktop-App)

1. Unter [Releases](../../releases) die Datei `okr-sparringspartner.zip` herunterladen.
2. In Claude: Einstellungen, Bereich Fähigkeiten (Capabilities), Skills, **Skill hochladen**.
3. ZIP auswählen. Fertig.

Skills brauchen einen bezahlten Claude-Plan. In Team- und Enterprise-Plänen muss die
Funktion eventuell vom Admin freigeschaltet sein.

### In Claude Code

```
/plugin marketplace add SvenHaferkamp/scale-up-coaching
/plugin install okr-sparringspartner@scale-up-coaching
```

Updates: `/plugin marketplace update scale-up-coaching`, danach Claude Code neu starten.

## Lizenz

[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.de): Du darfst die Skills
nutzen, teilen und anpassen, auch in deinem Unternehmen, mit Namensnennung. Kommerzielle
Weitergabe, etwa als Teil eines bezahlten Produkts oder einer Beratungsleistung Dritter,
ist ohne Absprache nicht erlaubt.
