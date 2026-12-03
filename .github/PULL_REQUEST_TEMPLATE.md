<!--
ANWEISUNG AN DEN AGENTEN (diesen Kommentarblock vor dem Absenden löschen):
- Der Leser hat KEINEN Kontext: kein Chatverlauf, kein Wissen über deine Sitzung. Dieser PR muss allein verständlich sein:
  was bearbeitet wurde, wann, warum, mit welchem Hintergrund, welche Entscheidungen und Alternativen, wie verifiziert, was offen ist.
- Titel: Conventional Commit (feat: / fix: / docs: / ci: / chore: / test: / refactor:). Das Typpräfix setzt das Typ-Label automatisch.
- Datumsangaben absolut (JJJJ-MM-TT). Kein „wie besprochen“, „siehe Chat“, „wie vorhin“.
- Nur Verifikation angeben, die du tatsächlich ausgeführt hast: Befehl UND echtes Ergebnis. Nicht Ausgeführtes unter „Nicht verifiziert“ nennen.
- Keine Geheimnisse, Tokens, Zugangsdaten oder personenbezogene Rohdaten.
- Nach weiteren Pushes diese Beschreibung aktualisieren, damit sie zum aktuellen Stand passt.
- Branch-Namen und Prüfbefehle: siehe AGENTS.md / CLAUDE.md des Repos.
-->

## Metadata

- Author: <Agent und Modell, z. B. Claude Code oder Codex>
- Date: <JJJJ-MM-TT, Tag der Erstellung>
- Requested by: <wer hat den Auftrag erteilt und in welchem Rahmen, ohne Zugangsdaten>
- Branch: <Branchname> → <Zielbranch>
- Art der Änderung: <Code, Tests, CI, Doku, Konfiguration, Abhängigkeiten>
- Design: <yes oder no>  <!-- yes = sichtbare Oberfläche geändert -->

## Verknüpfte Issues

<!--
Nur Schlüsselwörter schließen Issues: Closes / Fixes / Resolves #N (je Issue eigene Zeile).
- Vollständig erfüllt: „Closes #N“
- Teilweise oder unterstützend: „Refs #N“ plus ein Satz, was offen bleibt
- Ein Sammel-Issue (Epic) wird NIE mit Closes geschlossen. Nur seine Kinder.
- Kein Issue vorhanden? Erst eines anlegen (Vorlage wählen) und hier verlinken.
-->

- Closes #<N>

## Zusammenfassung

<!-- 2–4 Sätze ohne Kontext: Was ändert sich für Nutzer oder Betreiber? -->

## Warum (Anlass und Hintergrund)

<!--
Welches Problem oder Ziel gibt es? Seit wann? Welchen Zustand hat der betroffene Bereich vorher?
Welche früheren Issues/PRs sind relevant (#Nummer plus ein Satz)? Was muss ein Reviewer verstehen, um das hier zu bewerten?
-->

## Was wurde geändert

<!-- Nach Bereich oder Datei gruppiert, mit dem jeweiligen Zweck. Keine reine Dateiliste ohne Begründung. -->

-

## Nicht im Umfang

<!-- Was bewusst nicht geändert wurde, inkl. naheliegender Nachbarthemen. -->

-

## Entscheidungen und verworfene Alternativen

<!-- Entscheidung – Begründung – Alternative(n) – Grund der Ablehnung. Auch Entscheidungen, die du für den Besitzer offen lassen musstest. -->

-

## Verifikation

<!-- Exakte Befehle und echte Ergebnisse. Für Fehlerbehebungen: Nachweis alt (rot/fehlerhaft) und neu (grün/korrekt). -->

```
# Befehl
# Ergebnis
```

- [ ] Erforderliche CI-Checks sind auf dem aktuellen Head grün (Stand: <JJJJ-MM-TT hh:mm>)
- [ ] Neue und geänderte Pfade, inkl. mindestens ein Fehlerfall, sind automatisiert getestet
- [ ] Keine bestehende Assertion, kein Timeout und keine Retry-Einstellung wurde abgeschwächt, um grün zu werden

### Nicht verifiziert

<!-- Was wurde NICHT getestet oder konnte nicht getestet werden, und warum (z. B. kein Gerät, kein Zugriff, CI noch offen)? Wenn alles geprüft wurde: „Nichts“. -->

-

## Visuelles und Screenshot-/Golden-Tests

<!--
Nur bei sichtbarer Oberfläche, sonst „Nicht betroffen“.
Verfahren des Repos aus AGENTS.md/CLAUDE.md befolgen (neue vs. geänderte Baseline). Vorher/Nachher-Bilder verlinken.
Baselines nur übernehmen, wenn der Besitzer sie gesehen und freigegeben hat; Freigabe mit Datum nennen.
-->

Nicht betroffen.

## Schema, Umgebung, Geheimnisse, Migration

<!-- Datenbankmigrationen, neue oder geänderte Umgebungsvariablen, neue Secrets (nur NAMEN, nie Werte), Deploy-Reihenfolge. Sonst „Keine“. -->

Keine.

## Risiken und Rückfall

<!-- Was kann schiefgehen? Wie wird zurückgerollt? Auswirkungen auf Betrieb, Daten, Sicherheit. -->

-

## Offen und Folgearbeit

<!-- Alles, was noch zu tun ist. Jeder Punkt als eigenes Issue anlegen und hier mit #Nummer verlinken. Nichts stillschweigend offen lassen. Wenn nichts offen: „Nichts“. -->

-

## Abhängigkeiten

<!-- Wartet dieser PR auf einen anderen PR oder ein Issue (oder umgekehrt)? Warum? Zusätzlich nativ am Issue setzen (blocked by / blocking). -->

-

## Hinweise für Review und Merge

<!-- Worauf soll der Reviewer besonders achten? Welche Merge-Voraussetzungen gelten (grüne Checks, Review, Freigabe)? Wer entscheidet über den Merge? -->

-
