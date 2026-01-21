# Kontext, Zielbild, Scope (2 min)

- [ ] Für wen?
- [ ] Welches Problem?
- [ ] Welcher Mehrwert?
- [ ] Fokus: Top-3 Use-Cases

... + Was bewusst NICHT umgesetzt wurde - mit Begründung


# Quickstart (2 min)
Kurz zeigen:
- [ ] README.md: Setup, Start und Beispiele (Schnelleinstieg)
- [ ] Start per Kommando (nicht IDE-abhängig), z.B. über Maven Exec Plugin
- [ ] Build-Integrität: mvn clean test läuft fehlerfrei

**Wenn Drittpersonen das Projekt nicht in 3 Minuten starten können, ist es kein "fertiges" Gesamtwerk**

# Live-Demo (5 min) - Nur Beweis, nicht die Show
Genau folgende 4 Schritte zeigen:
- [ ] Start der Anwendung (so, wie es bei anderen auch funktionieren soll)
- [ ] 1-2 Eingaben im Kern-Use-Case
- [ ] Persistenz über SQLite: beenden, neu starten, Daten sind wieder da
- [ ] Optional (stark): 1 kleiner Randfall (z.B. ungültige Eingabe)

NICHT!!:
- Feature-Parade, lange Menü-Navigation oder "Terminal-Rundreise", Erklären statt Zeigen
- "Das würde auch noch funktionieren..." - ohne Nachweis

# Architektur & Design (5 min) > Sebastian
- [ ] kleine Architekturskizze zeigen (1 Folie reicht)
- [ ] Haupverantwortlichkeiten der Bausteine zeigen, z.B.:
   - [ ] UI (CLI/TUI)
   - [ ] Anwendung / Services
   - [ ] Domain (Geschäftsregeln)
   - [ ] Persistenz (Repository/DAO)
- [ ] Antworten auf die Fragen:

- Wo liegen die Geschäftsregeln - und warum dort?
- Wie verhindern Sie, dass UI und Persistenz Ihre Domain "verschmutzen"?
- Was macht Ihre Architektur testbar (Entkopplung, klare Schnittstellen)

# Clean Code & Refactoring (7 min)
- [ ] 1-2 konkrete Refactoring-Beispiele zeigen:
  - [ ] Vorher: Was war das Problem? (Code Smell, Unklarheit, Duplikate, zu große  Methoden, schlechte Namen, …)
  - [ ] Maßnahme: Welche Änderungen haben Sie vorgenommen?
  - [ ] Nachher: Was ist jetzt besser - und warum?
- [ ] Erwartung:
  - [ ] Refactoring ist begründet (Wartbarkeit, Lesbarkeit, Erweiterbarkeit)
  - [ ] Refactoring ist abgesichert (durch Tests, siehe nächste Überschrift)

BITTE NICHT: "wir haben refaktorisiert" - ohne Vorher/ Nachher und ohne Argumentation
QUALITÄT VOR QUANTITÄT: Lieber ein Beispiel sauber (Vorher > Maßnahme > Nachher mit Begründung und Testbezug) als zwei hektische

# Tests & TDD (7 min) 
- [ ] Zeigen Sie Ihre Teststrategie: 
  - [ ] Was testen Sie mit Unit Tests? (Domänenlogik, Regeln, kritische Funktionen)
  - [ ] Wo haben Sie bewusst nicht getestet - und warum?
  - [ ] Wie verhindern Sie fragile Tests?
-  [ ] Zeigen Sie 1-2 aussagekräftige Tests:
  - [ ] Ein Test für eine zentrale Regel (Domänenregel)
  - [ ] Ein Test für einen Randfall / Fehlerfall

Ideal im direkten Zusammenhang mit einem "Aha-Moment"
"Wir wollten X verbessern (Refactoring) - Tests haben uns dabei abgesichert"

# Automatisierung mit Maven und CI (4 min) > Luisa
- [ ] Diese Nachweise müssen sichtbar werden:
  - [ ] mvn clean test läuft fehlerfrei (lokal)
  - [ ] CI baut und testet automatisch (Github Actions)
  - [ ] Startbarkeit ist reproduzierbar (nicht IDE-abhängig)

Interpretation:
- Automatisierung ist Ihre "Qualitätsgatter": Sie merken früh, wenn etwas kippt
- CI ist nicht Deko - sie schützt Sie vor Überraschungen kurz vor Abgabe

# Agiles Arbeiten (3 min)
- [ ] Zeigen Sie kurz Ihre Prozessartefakte:
  - [ ] Product Backlog (User Stories, Priorisierung)
  - [ ] Kanban-Board (Flow, Reihenfolge, "Was haben wir bewusst nicht gemacht?")
  - [ ] Retros / Verbesserungsworkshops (kurz, aber dokumentiert)

Was gezeigt werden soll für Retros:
- Was haben wir gut gemacht?
- Was haben wir gelernt?
- Was machen wir nächstes Mal anders?
- Was ist uns noch rätselhaft?
- konkrete Spuren des agilen Arbeitens im Repository!!


# Abschluss (2 min) - Reflexion & nächste Schritte
- [ ] Wichtigste technische Erkenntnis (z.B. Architektur, Refactoring, Tests)
- [ ] Wichtigste Erkenntnis zur Zusammenarbeit (z.B. Board, Retro, Ownership)
- [ ] Nächster sinnvoller Schritt - qualitätsorientiert (nicht Feature-Sammeln)

<img width="891" height="476" alt="image" src="https://github.com/user-attachments/assets/e7655154-ab68-46cc-a594-b61005217ade" />
<img width="893" height="467" alt="image" src="https://github.com/user-attachments/assets/c94edec5-c3f3-4b9d-bf3c-208b5fe2c3cd" />
<img width="899" height="477" alt="image" src="https://github.com/user-attachments/assets/acc1898e-3766-47b1-911e-4739b641e88d" />
