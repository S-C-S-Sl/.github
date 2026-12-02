<!--
Der Titel dieses Pull Requests erscheint in den automatisch erzeugten Release Notes.
Er beschreibt die Wirkung für Anwender und endet mit der Ticketnummer in Klammern,
z. B. "Preishistorie eines Produkts abrufbar (PROJ-123)".
-->

## Ticket
<!-- Ticketnummer, z. B. PROJ-123 -->

## Was ändert sich für Anwender?
<!-- Ein bis zwei Sätze. Gibt es keine Auswirkung, "keine" schreiben. -->

## Art der Änderung
<!-- Genau ein Label der Art setzen. Es richtet sich nach dem Ticket-Typ:
     User Story = feature, Bug = bug, Aufgabe = ci, architecture, refactoring oder technical -->
- [ ] `feature`: User Story
- [ ] `bug`: Bug
- [ ] `ci`: CI-Aufgabe (erscheint nicht in den Release Notes)
- [ ] `architecture`: Änderung der Architektur (erscheint nicht in den Release Notes)
- [ ] `refactoring`: Refactoring (erscheint nicht in den Release Notes)
- [ ] `technical`: technische Aufgabe, wenn keines der drei passt (erscheint nicht in den Release Notes)

Zusätzlich, nur bei `feature` oder `bug`:
- [ ] `breaking`: inkompatible Änderung (erhöht die Major-Version, ein Commit im PR enthält `+semver: major`)

## Checkliste
- [ ] Titel beschreibt die Wirkung und endet mit der Ticketnummer
- [ ] Genau ein Label der Art gesetzt, bei einer inkompatiblen Änderung zusätzlich `breaking`
- [ ] Bei `breaking`: ein Commit enthält `+semver: major`
- [ ] Tests laufen
- [ ] Doku angepasst, falls nötig
