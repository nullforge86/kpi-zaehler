# KPI-Zähler

Ein Stückzähler als einzelne HTML-Datei. Keine Installation und kein Download nötig.

**Direkt im Browser starten:** https://nullforge86.github.io/kpi-zaehler/

Alternativ lässt sich die `index.html` auch lokal per Doppelklick öffnen.

## Bedienung

- **Enter** zählt +1 für die laufende Uhrzeit-Stunde (z. B. 08:00 bis 09:00).
- **Rücktaste** nimmt die letzte Buchung zurück, auch wenn sie aus der vorigen Stunde stammt.
- Zur vollen Stunde springt der Zähler automatisch auf die nächste Stunde. Die alten Werte bleiben in der Tabelle stehen.
- **CSV speichern** lädt die Tagesliste als Datei herunter, die Excel direkt öffnet.

## Schicht und Ziel

Voreingestellt ist eine Schicht von 07:30 bis 15:30 mit Pause von 11:00 bis 11:30. Daraus ergeben sich angebrochene Stunden (07:30–08:00, 11:30–12:00, 15:00–15:30), für die das Ziel anteilig berechnet wird. Bei einem Ziel von 60 pro Stunde sind das dort 30 Stück.

Ziel pro Stunde, Schichtzeiten und Pause lassen sich unten unter **Einstellungen** ändern.

## Speicherung

Die Zählungen werden im Browser (localStorage) pro Tag gespeichert. Ein versehentlich geschlossener Tab verliert also nichts. Jeder neue Tag startet bei null. Unter **Einstellungen → Heutigen Tag zurücksetzen** lässt sich der laufende Tag von Hand auf null setzen. Wer den Browserverlauf samt Websitedaten löscht, löscht auch die Zählungen.
