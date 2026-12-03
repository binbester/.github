---
name: Sammel-Issue (Epic)
about: Ein Ziel, das aus mehreren einzeln lieferbaren Kind-Issues besteht (GitHub Sub-issues).
title: "<Ziel als Ergebnis, z. B. „Kontolöschung ist produktionsreif“>"
labels: ""
---
<!--
ANWEISUNG AN DEN AGENTEN (diesen Kommentarblock vor dem Absenden löschen):
- Ein Sammel-Issue beschreibt ein ZIEL, keine Umsetzung. Jede einzeln lieferbare Arbeit ist ein eigenes Kind-Issue.
- Der Leser hat KEINEN Kontext. Datumsangaben absolut (JJJJ-MM-TT). Kein „wie besprochen“.
- Kinder sind NATIVE GitHub-Sub-issues und die Quelle der Wahrheit:
    gh issue create --parent <NR-DIESES-EPICS> ...      (neues Kind)
    gh api -X POST repos/OWNER/REPO/issues/<EPIC>/sub_issues -F sub_issue_id=<ID-DES-KINDS>   (bestehendes Kind; numerische id, nicht Nummer)
  Die Liste unten spiegelt nur zur Lesbarkeit.
- Labels beim Anlegen per CLI setzen: gh issue create --label <feature|bug|chore> --label <p0|p1|p2>
- Ein PR schließt das Epic NICHT (kein „Closes #<Epic>“). Nur Kinder werden per PR geschlossen.
- Die Zeilen unter „Metadata“ werden maschinell gelesen. Format nicht ändern.
-->

## Metadata

- Type: <feature, bug oder chore: überwiegende Art der Kinder>
- Priority: <p0, p1 oder p2>
- Design: <yes oder no>
- Created: <JJJJ-MM-TT>
- Author: <Agent und Modell, z. B. Claude Code oder Codex>
- Requested by: <wer hat den Auftrag erteilt und in welchem Rahmen, ohne Zugangsdaten>

## Ziel

<!-- Was ist am Ende wahr, das heute nicht wahr ist? Ohne Kontext verständlich. -->

## Kontext und Hintergrund

<!-- Ausgangslage, beteiligte Bereiche, relevante frühere Issues/PRs (#Nummer plus ein Satz). -->

## Warum jetzt

<!-- Anlass, Risiko, Termin oder Release-Bezug. -->

## Entscheidungen und verworfene Alternativen

<!-- Warum dieser Zuschnitt in Kinder? Welche Alternativen (anderer Zuschnitt, anderes Vorgehen) wurden verworfen? -->

## Nicht im Umfang

-

## Kinder (Spiegel der nativen Sub-issues)

<!-- Je Kind: #Nummer, Titel, ein Satz Zweck, Reihenfolge/Blocker. Wird bei Änderungen der Sub-issues aktualisiert. -->

- [ ] #<NR> <Titel>: <Zweck>

## Reihenfolge und Abhängigkeiten

<!-- Welches Kind muss vor welchem? Per --blocked-by nativ gesetzt. Hier kurz die Begründung. -->

## Definition of Done

- [ ] Alle nativen Sub-issues sind geschlossen oder mit Begründung zurückgezogen (Kommentar am Kind)
- [ ] Das Ziel oben ist vollständig erreicht, nicht nur eine Teilmenge
- [ ] Offene Nachzüge stehen als eigene Issues, nicht stillschweigend offen
- [ ] Das Gesamtziel wurde verifiziert (nicht nur die Einzelteile): <wie>

## Offene Fragen und Annahmen

-

## Stand

- <JJJJ-MM-TT>: Epic angelegt. Kinder: <Anzahl>, erledigt: 0.
