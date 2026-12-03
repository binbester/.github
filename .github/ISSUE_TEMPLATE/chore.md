---
name: Chore / Technische Schulden
about: Wartung, Aufräumen, Tooling, Tests, CI, Abhängigkeiten, Doku. Keine neue Produktfunktion.
title: "chore: <kurzer, konkreter Titel>"
labels: chore
---
<!--
ANWEISUNG AN DEN AGENTEN (diesen Kommentarblock vor dem Absenden löschen):
- Der Leser hat KEINEN Kontext. Erkläre auch, WARUM die Arbeit nötig ist und was passiert, wenn sie unterbleibt.
- Keine Formulierungen wie „wie besprochen“. Datumsangaben absolut (JJJJ-MM-TT).
- Keine sichtbare Verhaltensänderung einschmuggeln. Gehört sie dazu, ist es ein Feature oder Bug.
- Keine Geheimnisse, Tokens, Zugangsdaten oder personenbezogene Rohdaten.
- Labels und Beziehungen beim Anlegen per CLI setzen (siehe docs/agent-guide.md):
  gh issue create --label chore --label p2 [--parent N] [--blocked-by N,M]
- Die Zeilen unter „Metadata“ werden maschinell gelesen. Format nicht ändern.
-->

## Metadata

- Type: chore
- Priority: <p0, p1 oder p2>
- Design: <yes oder no>
- Created: <JJJJ-MM-TT>
- Author: <Agent und Modell, z. B. Claude Code oder Codex>
- Requested by: <wer hat den Auftrag erteilt und in welchem Rahmen, ohne Zugangsdaten>
- Kind: <Refactor, Tests, CI/Tooling, Abhängigkeiten, Doku oder Betrieb>

## Zusammenfassung

<!-- 2–3 Sätze ohne Kontext: Was wird geändert und warum? -->

## Kontext und Hintergrund

<!-- Wie ist der Zustand heute? Welche Teile sind betroffen? Frühere relevante Issues/PRs (#Nummer plus ein Satz). -->

## Anlass

<!-- Warum jetzt? Welches Risiko, welche Reibung oder welcher Mangel besteht? Beleg verlinken (CI-Lauf, Advisory, Messung). -->

## Geplante Änderung

## Entscheidungen und verworfene Alternativen

<!-- Entscheidung – Begründung – Alternative – Grund der Ablehnung. -->

## Umfang

-

## Nicht im Umfang

<!-- Keine stillen Produktänderungen, keine weiteren Aufräumstellen ohne eigenen Auftrag. -->

-

## Betroffene Stellen

-

## Akzeptanzkriterien

- [ ]
- [ ] Verhalten außerhalb des Umfangs ist unverändert (belegt durch grüne bestehende Tests)
- [ ] Die im Repo vorgeschriebenen Checks sind grün (siehe AGENTS.md / CLAUDE.md)

## Verifikation

<!-- Exakte Befehle und erwartetes Ergebnis. -->

## Beziehungen

- Parent (Sammel-Issue): keins
- Blocked by: keins
- Blocking: keins
- Verwandt: keins

## Offene Fragen und Annahmen

-

## Stand

- <JJJJ-MM-TT>: Issue angelegt, noch nicht begonnen.
