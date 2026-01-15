Projektidee: 
Planungssystem zur Schichteinteilung von Mitarbeiter:innen

Entitäten
- Employee (Mitarbeitendeninformationen: Name, ID, Stundenanzahl)
- Shift (Datum, Wochentag, SchichtNr., Uhrzeit Start, Uhrzeit Ende, Stundenanzahl, benötigte Mitarbeiter:innen)
- ShiftSchedule (Zuordnung von Mitarbeitenden zu den Schichten)

Features
- Hinzufügen und Verwalten von Mitarbeiter:innen
- Schichtinformationen eingeben und speichern
- Kapazitäten der Mitarbeitern eintragen (Wann könnte wer arbeiten?)
- System erstellt auf Basis von Schichtinformation und Kapazitäten den Schichtplan
- Erstellten Schichtplan anzeigen und exportieren (CSV?)

Wie soll es aussehen?
MENÜ
- 1 Mitarbeiter anlegen / bearbeiten
- 2 leeren Wochenschichtplan anzeigen (Informationen sind schon eingetragen, Beispiel für eine Woche)
- 3 Kapazitäten eintragen
- 4 Schichtplan generieren
- 
- Ergebnis: Tabelle mit den einzelnen Schichten und die eingetragenen Mitarbeiter:innen

Umsetzungsschritte:
- SQLite Tabelle für Mitarbeiter > Informationen können eingetragen, gespeichert und wieder aufgerufen werden
- SQLite Tabelle für Schichtplan > Informationen eintragen, speichern, aufrufen
