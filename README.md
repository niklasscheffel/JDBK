# Lern-Apps

Apps zum selbstständigen Lernen. Jede App ist eine einzelne HTML-Datei, läuft im Browser und sendet keine Daten ins Netz. Der Lernstand bleibt im Browser des Geräts.

| App | Ordner | Inhalt |
|---|---|---|
| Lern-Log Mathe | `lernlog-mathe/` | Check-in und Check-out je Einheit mit Lernort, Stationen, Serie, Abzeichen und Ansicht für die Lehrkraft; Pilot zur Vorklausur 1.3.2027. Konfiguration (Ferien, Blöcke, Stationen) im `CFG`-Block am Anfang des Skripts. Kurslink: `lernlog-mathe/?zeiten=Mo0745,Mi0745&klausur=2027-03-08&wechsel=2027-02-01` (zwei 90-Minuten-Fenster; `klausur` und `wechsel` optional) |
| Denkhappen HF 5 Personal (freiwillig) | `hf5-personal/` | BWL: Arbeitsvertrag, Entgeltabrechnung, Sozialversicherung und Altersvorsorge, Kündigung, Betriebsrat, Weiterbildung |

Die Inhalte jeder App liegen zusätzlich als JSON in `quellen/`. Erstellt mit dem Skill `denkhappen-gamification`.

Tipp für Schüler:innen: Die App zum Home-Bildschirm hinzufügen, damit der Lernstand erhalten bleibt.
