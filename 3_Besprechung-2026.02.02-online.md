# Fortschrittsbesprechung / Feedback zum Code
- Datenbank wurde nochmal komplett überarbeitet (Test Datenbank für die Tests, sauber getrennt von tatsächlicher Datenbank)
- WorkScheduleGenerator für Stufe 1 ist soweit fertig, es fehlt nur noch die Anzeige im UI
- an einigen Stellen wurde schon refactored
   > Bezeichnungen (Databank > Database)


# Planning
Aufgabenteilung:
TO DOs:
- [ ] Aufräumen > Reader für Integer und String in eine Klasse + für beides Buffered Reader oder Scanner benutzen > André
- [ ] Alle Ausgaben auf Deutsch machen > Fabi
- [ ] Variablen usw. auf Englisch benennen 
- [ ] Ausgabe der Employees schöner machen (eine Zeile pro Mitarbeiter) > Fabi
- [ ] UI delete Employees überarbeiten > Fabi
- [ ] Stunden der Mitarbeiter müssen beim Erstellen von Mitarbeitern noch hinzugefügt werden > DB 
- [ ] WorkScheduleGenerator fertig > Luisa
- [X] Klasse Shift raus, stattdessen ShiftAssignment verwenden > wenn noch keine Mitarbeiter hinzugefügt sind, dann einfach Null > Luisa
       > Doch getrennt lassen, so ist es sauberer (und Record wiederspricht dem Gedanken, dass es veränderbar ist und Mitarbeiter hinzugefügt werden sollten)
- [ ] Datenbank > Sebastian