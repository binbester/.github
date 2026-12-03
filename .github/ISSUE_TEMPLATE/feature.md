---
name: Feature
about: Neue oder erweiterte Funktion. Muss ohne Vorwissen verständlich sein.
title: "feat: <kurzer, konkreter Titel>"
labels: feature
---
<!--
ANWEISUNG AN DEN AGENTEN (diesen Kommentarblock vor dem Absenden löschen):
- Der Leser hat KEINEN Kontext: kein Chatverlauf, keine Erinnerung, keine Absprachen.
  Schreibe so, dass ein neuer Agent oder Mensch allein aus diesem Issue loslegen kann.
- Keine Formulierungen wie „wie besprochen“, „siehe oben“, „das Problem von vorhin“.
  Datumsangaben immer absolut (JJJJ-MM-TT), nie „heute“ oder „gestern“.
- Nichts erfinden. Unbekanntes unter „Offene Fragen und Annahmen“ eintragen.
- Keine Geheimnisse, Tokens, Zugangsdaten oder personenbezogene Rohdaten.
- Labels und Beziehungen beim Anlegen per CLI setzen (siehe docs/agent-guide.md):
  gh issue create --label feature --label p1 [--parent N] [--blocked-by N,M]
- Die Zeilen unter „Metadata“ werden maschinell gelesen. Format nicht ändern.
-->

## Metadata

- Type: feature
- Priority: <p0, p1 oder p2>
- Design: <yes oder no>  <!-- yes = sichtbare Oberfläche oder Designvorgaben ändern sich -->
- Created: <JJJJ-MM-TT>
- Author: <Agent und Modell, z. B. Claude Code oder Codex>
- Requested by: <wer hat den Auftrag erteilt und in welchem Rahmen, ohne Zugangsdaten>

## Zusammenfassung

<!-- 2–3 Sätze, die ohne jeden Kontext verständlich sind: Was soll gebaut werden und warum? -->

## Kontext und Hintergrund

<!--
Was muss ein Leser über den betroffenen Bereich wissen? Wie funktioniert er heute?
Welche Teile des Systems sind beteiligt (Dateien, Module, Dienste)? Links statt Einfügen.
Welche früheren Entscheidungen, Issues oder PRs sind relevant (#Nummer mit einem Satz Erklärung)?
-->

## Problem oder Anlass

<!-- Was ist heute falsch, fehlend oder unvollständig? Seit wann bekannt? Woher stammt die Erkenntnis (Beleg, Link)? -->

## Soll-Verhalten

<!-- Konkret und beobachtbar. Normalfall, Ladezustand, Fehlerfall, Abbruch, leerer Zustand. -->

## Entscheidungen und verworfene Alternativen

<!--
Was wurde bereits entschieden und warum? Welche Alternativen wurden betrachtet und warum nicht gewählt?
Format: Entscheidung – Begründung – Alternative(n) – Grund der Ablehnung.
Wenn noch nichts entschieden ist: „Keine Vorentscheidung“ und die Optionen unter „Offene Fragen“ aufführen.
-->

## Umfang

<!-- Was gehört in dieses Issue. Eine unabhängig lieferbare, einzeln reviewbare Einheit. Ist mehr nötig: Sammel-Issue plus Kinder. -->

-

## Nicht im Umfang

<!-- Was bewusst nicht mit erledigt wird, inkl. naheliegender Nachbarthemen. -->

-

## Betroffene Stellen

<!-- Dateien, Module, Schnittstellen, Dokumente, die vermutlich angefasst werden. Hinweise, keine fertige Lösung. -->

-

## Akzeptanzkriterien

<!-- Vollständig und unabhängig prüfbar. Jedes Kriterium ist ein Haken, den ein Dritter nachprüfen kann. -->

- [ ]
- [ ] Neue und geänderte Pfade (inkl. mindestens ein Fehlerfall) sind automatisiert getestet
- [ ] Die im Repo vorgeschriebenen Checks sind grün (siehe AGENTS.md / CLAUDE.md)

## Verifikation

<!-- Exakte Befehle, Checks oder manuelle Schritte, mit denen Fertigstellung belegt wird. Bei UI: Screenshots bzw. das Screenshot-/Golden-Verfahren des Repos. -->

## Beziehungen

<!--
Native GitHub-Beziehungen sind maßgeblich und beim Anlegen zu setzen (--parent, --blocked-by, --blocking).
Hier zusätzlich lesbar festhalten, mit je einem Satz, WARUM die Beziehung besteht.
-->

- Parent (Sammel-Issue): keins
- Blocked by: keins
- Blocking: keins
- Verwandt: keins

## Offene Fragen und Annahmen

<!-- Was ist unklar? Welche Annahmen wurden getroffen, die jemand bestätigen sollte? -->

-

## Stand

<!--
Erstanlage: „<JJJJ-MM-TT>: Issue angelegt, noch nicht begonnen.“
Fortschritt NICHT hier fortschreiben, sondern als Kommentar im Format aus docs/agent-guide.md.
-->

- <JJJJ-MM-TT>: Issue angelegt, noch nicht begonnen.
