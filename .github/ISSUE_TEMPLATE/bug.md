---
name: Bug
about: Fehler, Regression oder falsches Verhalten. Muss ohne Vorwissen reproduzierbar sein.
title: "fix: <kurze Beschreibung des Fehlverhaltens>"
labels: bug
---
<!--
ANWEISUNG AN DEN AGENTEN (diesen Kommentarblock vor dem Absenden löschen):
- Der Leser hat KEINEN Kontext. Schreibe so, dass jemand den Fehler allein aus diesem Issue nachstellen kann.
- Keine Formulierungen wie „wie besprochen“, „siehe oben“. Datumsangaben absolut (JJJJ-MM-TT).
- Beobachtung (gemessen) und Vermutung (Hypothese) strikt trennen. Eine nicht bewiesene Ursache nie als Tatsache schreiben.
- Keine Geheimnisse, Tokens, Zugangsdaten oder personenbezogene Rohdaten.
- Labels und Beziehungen beim Anlegen per CLI setzen (siehe docs/agent-guide.md):
  gh issue create --label bug --label p1 [--parent N] [--blocked-by N,M]
- Die Zeilen unter „Metadata“ werden maschinell gelesen. Format nicht ändern.
-->

## Metadata

- Type: bug
- Priority: <p0, p1 oder p2>
- Design: <yes oder no>  <!-- yes = sichtbare Oberfläche betroffen -->
- Created: <JJJJ-MM-TT>
- Author: <Agent und Modell, z. B. Claude Code oder Codex>
- Requested by: <wer hat den Auftrag erteilt und in welchem Rahmen, ohne Zugangsdaten>
- Discovered: <JJJJ-MM-TT, und wie: Nutzerhinweis, CI-Lauf, Review, eigener Test>

## Zusammenfassung

<!-- 2–3 Sätze ohne Kontext: Was geht kaputt, unter welcher Bedingung, mit welcher Auswirkung? -->

## Kontext und Hintergrund

<!-- Was ist der betroffene Bereich und wie ist er gedacht zu funktionieren? Beteiligte Dateien oder Module. Frühere relevante Issues/PRs (#Nummer plus ein Satz). -->

## Erwartetes Verhalten

## Tatsächliches Verhalten

<!-- Gemessen und beobachtet, mit exakten Meldungen oder Werten. -->

## Reproduktion

<!-- Ausgangszustand, Umgebung (lokal, CI, Gerät, Browser, Version/Commit), minimale nummerierte Schritte. Tritt der Fehler nur manchmal auf: Häufigkeit nennen. -->

1.
2.
3. Beobachtung:

## Belege

<!-- Links zu CI-Läufen, Job-IDs, Artefakten, Logs, Screenshots mit Datum. Keine Geheimnisse. -->

-

## Analyse und Hypothesen

<!--
Bewiesene Ursache: <ja/nein und womit bewiesen>.
Hypothesen, jeweils als Hypothese gekennzeichnet, und was sie bestätigen oder widerlegen würde.
Bereits ausgeschlossene Ursachen mit Begründung.
-->

## Entscheidungen und verworfene Alternativen

<!-- z. B. warum kein Timeout erhöhen, kein Retry, kein Test abschwächen. Entscheidung – Begründung – Alternative – Grund der Ablehnung. -->

## Umfang

-

## Nicht im Umfang

<!-- Was dieser Fix bewusst nicht anfasst. Ursache vor Produktkorrektur nachweisen. Keine Tests abschwächen, keine stillen Wiederholungen als „Fix“. -->

-

## Akzeptanzkriterien

- [ ] Der beschriebene Fall ist behoben und unabhängig nachstellbar (alt: fehlerhaft, neu: korrekt)
- [ ] Ein Regressionstest oder kontrollierter Alt/Neu-Nachweis sichert das Verhalten
- [ ] Bestehende Assertions sind nicht abgeschwächt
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
