# R6 Aim Trainer

Eigenständiger Aim Trainer mit **1:1-Sensitivity aus Rainbow Six Siege**. Keine Installation, läuft offline.

## Starten (PC)

1. [**R6.Aim.Trainer.exe herunterladen**](https://github.com/nnordmann/r6-aim-trainer/raw/main/R6.Aim.Trainer.exe)
2. Doppelklicken. Windows SmartScreen meckert evtl. („Unbekannter Herausgeber") → „Weitere Informationen" → „Trotzdem ausführen".
3. **GameSettings.ini importieren** klicken (`Dokumente\My Games\Rainbow Six - Siege\<ID>\GameSettings.ini`) – oder Werte von Hand eintragen. Modus anklicken, los.

Ohne exe geht's auch: `index.html` direkt im Browser öffnen.

## Selbst bauen

```
npm install
npm run dist   # → dist/R6.Aim.Trainer.exe
```

## Einstellungen

| Feld | Wo in R6 |
|---|---|
| Sensitivity horizontal / vertikal | Optionen → Steuerung → Maus-Sensibilität |
| Field of View | Optionen → Anzeige → Sichtfeld |
| MouseSensitivityMultiplierUnit | `Dokumente/My Games/Rainbow Six - Siege/<ID>/GameSettings.ini` (Standard 0.02) |
| Maus-DPI | Software deiner Maus (nur für die cm/360-Anzeige) |

Formel: `Grad pro Maus-Count = Sens × Multiplier × 0.2864789`. Die cm/360-Anzeige kannst du mit R6 vergleichen.

## Modi

- **Gridshot** – 3 Ziele gleichzeitig, möglichst viele Treffer.
- **Flick** – weite Flicks, mit Over/Undershoot-Auswertung und ms pro Ziel.
- **Kopfhöhe** – kleine Ziele nur auf einer Linie: Fadenkreuz auf Kopfhöhe halten, horizontal flicken.
- **Tracking** – einem Ziel mit wechselnder Richtung folgen, gemessen wird die Zeit auf dem Ziel.
- **Peek** – Winkel halten: ein Ziel kommt kurz hinter einer Kante raus, gemessen wird die Reaktionszeit in ms.
- **Warm-up** – Gridshot, Flick und Tracking nacheinander mit Gesamtauswertung.

Nach jeder Runde: großes Ergebnis, Vergleich zum Bestwert, **Trefferbild** (wo deine Schüsse relativ zur Zielmitte lagen) und **Verlauf** über alle Runden pro Modus und Visier.

Einstellbar: Rundenlänge, Zielgröße, Fadenkreuz-Größe und -Farbe.

## Visier (ADS)

Wie in R6 gibt es für 1.0x, 1.5x, 2.0x, 2.5x, 3.0x, 4.0x, 5.0x und 12.0x je eine ADS-Sens (Standard 50, wird mit importiert) und wählst vor der Runde, womit du spielst: Hüfte oder ein Visier. Im Visier wird das Sichtfeld entsprechend gezoomt und die Ziele liegen näher beieinander – du trainierst also genau die Mausbewegung für dieses Visier. Bestwerte werden pro Visier gespeichert.

Annahme: ADS 50 = gleiches Gefühl wie Hüfte relativ zum Zoom. Wenn es sich anders anfühlt als im Spiel, ADS-Wert anpassen.

## Sound

Treffer-, Fehlschuss- und Rundenende-Sounds; per Haken abschaltbar.

Einstellungen und Bestwerte werden lokal im Browser gespeichert.
