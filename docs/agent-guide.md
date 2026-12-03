# Leitfaden für KI-Agenten: Issues und PRs

Dieser Leitfaden gilt für alle Repos von binbester. Issues und PRs werden ausschließlich von KI-Agenten (Claude Code, Codex) geschrieben und gelesen. Jede Notiz muss für einen Leser ohne Kontext allein verständlich sein: was bearbeitet wurde, wann, warum, Hintergrund, Entscheidungen und Alternativen, Verifikation, was offen ist.

## Grundregeln

1. Lies zuerst die AGENTS.md bzw. CLAUDE.md des Repos (Befehle, Branch-Regeln, Tests).
2. Der Leser hat keinen Chatverlauf. Keine Formulierungen wie „wie besprochen“, „siehe oben“. Datumsangaben absolut (JJJJ-MM-TT).
3. Keine Geheimnisse, Tokens, Zugangsdaten oder personenbezogene Rohdaten in Issues, PRs oder Kommentaren.
4. Beobachtung und Vermutung trennen. Nur Ausgeführtes als verifiziert melden.
5. Offenes wird ein eigenes Issue, nie stillschweigend liegen gelassen.

## Issue anlegen

Die Web-Formulare werden von Agenten nicht benutzt. `gh issue create --template` kann nicht mit `--body`/`--body-file` kombiniert werden. Deshalb: Vorlage aus `.github/ISSUE_TEMPLATE/<art>.md` lesen (im Repo, sonst aus binbester/.github), ausfüllen, den Anweisungs-Kommentarblock löschen und den Body per Datei übergeben. Labels, Eltern und Abhängigkeiten immer als Flags mitgeben.

```bash
gh issue create \
  --title "feat: kurzer, konkreter Titel" \
  --body-file /tmp/issue.md \
  --label feature --label p1 \
  --parent 123 \          # optional: Sammel-Issue
  --blocked-by 200,201    # optional: native Abhängigkeit
```

- Typ-Label: `feature`, `bug` oder `chore`. Priorität: `p0` (Blocker), `p1` (wichtig), `p2` (normal). Zusätzlich `design` bei sichtbarer Oberfläche.
- Die Zeilen unter `## Metadata` (`Type:`, `Priority:`, `Design:`) müssen mit den Labels übereinstimmen. Ein Sicherheitsnetz-Workflow (siehe README) ergänzt fehlende Labels daraus.
- Fehlschlagen die `--parent`/`--blocked-by`-Flags (GraphQL gesperrt, z. B. in manchen Cloud-Sitzungen), nutze die REST-Endpunkte mit numerischen IDs:

```bash
CHILD_ID=$(gh api repos/OWNER/REPO/issues/CHILD --jq .id)
gh api -X POST repos/OWNER/REPO/issues/PARENT/sub_issues -F sub_issue_id=$CHILD_ID
BLOCKER_ID=$(gh api repos/OWNER/REPO/issues/BLOCKER --jq .id)
gh api -X POST repos/OWNER/REPO/issues/CHILD/dependencies/blocked_by -F issue_id=$BLOCKER_ID
```

- Ohne `gh`: das Issue über die GitHub-API oder den GitHub-Connector anlegen, `labels` im Aufruf mitgeben, Beziehungen danach setzen.

## Sammel-Issues (Epics)

Kinder sind native Sub-issues. Die Kinderliste im Body ist nur ein Spiegel. Ein PR schließt das Epic nie; Kinder werden per `Closes #N` im PR geschlossen. Das Epic schließt, wer die Definition of Done geprüft hat.

## Fortschritt und Entscheidungen im Issue

Fortschritt als Kommentar, nicht durch Umschreiben des Bodys. Format:

```markdown
**Statusupdate <JJJJ-MM-TT hh:mm Europe/Berlin>** – <Agent und Modell>
- Erledigt: <was, mit Links auf PR/Commit>
- Entscheidung: <was und warum, verworfene Alternative>
- Verifiziert: <Befehl und Ergebnis>
- Offen: <was bleibt, mit #Nummer neuer Issues>
- Nächster Schritt: <konkret>
```

## Pull Request anlegen

Vorlage `.github/PULL_REQUEST_TEMPLATE.md` ausfüllen, Anweisungsblock löschen, per Datei übergeben:

```bash
gh pr create --title "fix: kurzer Titel" --body-file /tmp/pr.md --base main
```

- Titel im Conventional-Commit-Format. Das Präfix setzt das Typ-Label (Sicherheitsnetz-Workflow).
- `Closes #N` nur, wenn das Issue vollständig erledigt ist. Sonst `Refs #N` plus ein Satz, was offen bleibt.
- Nach weiteren Pushes die Beschreibung aktualisieren (`gh pr edit --body-file`).
- Gehört zu einer Änderung ein Folgeschritt, lege dafür ein Issue an und verlinke es unter „Offen und Folgearbeit“.

## Vorschlag für AGENTS.md / CLAUDE.md (pro Repo)

```markdown
## Issues und Pull Requests
- Regeln: https://github.com/binbester/.github/blob/main/docs/agent-guide.md
- Vorlagen: .github/ISSUE_TEMPLATE/*.md und .github/PULL_REQUEST_TEMPLATE.md (kommen aus binbester/.github, wenn das Repo keine eigenen hat).
- Issues nur per `gh issue create --body-file ... --label <feature|bug|chore> --label <p0|p1|p2>`; Eltern/Abhängigkeiten per --parent/--blocked-by.
- Jedes Issue und jeder PR ist ohne Chatkontext verständlich: was, wann, warum, Hintergrund, Entscheidungen und Alternativen, Verifikation, Offenes.
- PR schließt nur Kind-Issues (Closes #N), nie ein Sammel-Issue.
```
