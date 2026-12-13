# R6 Aim Trainer

Eigenständiger Aim Trainer mit **1:1-Sensitivity aus Rainbow Six Siege**. Eine einzige HTML-Datei, keine Installation, läuft offline.

## Starten (PC)

1. Repo als ZIP runterladen (grüner Button „Code" → „Download ZIP") und entpacken.
2. `index.html` doppelklicken → öffnet im Browser (Chrome/Edge empfohlen).
3. Deine R6-Werte eintragen, Modus anklicken, los.

## Einstellungen

| Feld | Wo in R6 |
|---|---|
| Sensitivity horizontal / vertikal | Optionen → Steuerung → Maus-Sensibilität |
| Field of View | Optionen → Anzeige → Sichtfeld |
| MouseSensitivityMultiplierUnit | `Dokumente/My Games/Rainbow Six - Siege/<ID>/GameSettings.ini` (Standard 0.02) |
| Maus-DPI | Software deiner Maus (nur für die cm/360-Anzeige) |

Formel: `Grad pro Maus-Count = Sens × Multiplier × 0.2864789`. Die cm/360-Anzeige kannst du mit R6 vergleichen.

## Modi

- **Gridshot** – 3 Ziele gleichzeitig, möglichst viele Treffer in 30 s.
- **Flick** – weite Flicks. Am Ende sagt dir die **Over/Undershoot-Analyse**, ob du über das Ziel hinausschießt oder zu kurz ziehst.
- **Tracking** – einem Ziel mit wechselnder Richtung folgen, gemessen wird die Zeit auf dem Ziel.

Einstellungen und Bestwerte werden lokal im Browser gespeichert.
