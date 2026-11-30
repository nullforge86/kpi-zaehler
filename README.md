# KPI-Zähler

Ein Stückzähler als einzelne HTML-Datei. Keine Installation, kein Server, keine Internetverbindung nötig. Datei im Browser öffnen und loslegen.

## Bedienung

- **Enter** zählt +1 für die laufende Uhrzeit-Stunde (z. B. 08:00 bis 09:00).
- **Rücktaste** oder **−** nimmt einen Zähler zurück.
- Um volle Stunde springt der Zähler automatisch auf die nächste Stunde. Die alten Werte bleiben in der Tabelle stehen.
- **Tagesliste kopieren** legt die Stundenwerte in die Zwischenablage, z. B. zum Einfügen in Excel oder eine Mail.

## Schicht und Soll

Voreingestellt ist eine Schicht von 07:30 bis 15:30 mit Pause von 11:00 bis 11:30. Daraus ergeben sich angebrochene Stunden (07:30–08:00, 11:30–12:00, 15:00–15:30), für die das Soll anteilig berechnet wird. Bei einem Soll von 60 pro Stunde sind das dort 30 Stück.

Soll pro Stunde, Schichtzeiten und Pause lassen sich unten unter **Einstellungen** ändern.

## Speicherung

Die Zählungen werden im Browser (localStorage) pro Tag gespeichert. Ein versehentlich geschlossener Tab verliert also nichts. Jeder neue Tag startet bei null. Wer den Browserverlauf samt Websitedaten löscht, löscht auch die Zählungen.
