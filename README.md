# binbester/.github

Standard-Community-Dateien für alle Repos von binbester (Issue-Vorlagen, PR-Vorlage, Label-Workflow). Dieses Repo ist öffentlich. Es enthält keine projektspezifischen oder geheimen Inhalte.

Issues und PRs werden von KI-Agenten (Claude Code, Codex) geschrieben und gelesen. Deshalb sind die Vorlagen darauf ausgelegt, dass jeder Eintrag ohne Vorwissen verständlich ist.

## Inhalt

| Pfad | Zweck |
|---|---|
| `.github/ISSUE_TEMPLATE/feature.md`, `bug.md`, `chore.md`, `epic.md` | Markdown-Vorlagen, von Agenten ausgefüllt |
| `.github/ISSUE_TEMPLATE/config.yml` | Leere Web-Issues aus |
| `.github/PULL_REQUEST_TEMPLATE.md` | PR-Vorlage |
| `.github/workflows/agent-labels.yml` | Wiederverwendbarer Workflow, setzt fehlende Labels nachträglich |
| `callers/agent-labels.yml` | Aufrufer-Datei, gehört in jedes Repo nach `.github/workflows/` |
| `docs/agent-guide.md` | Anweisungen an Agenten, inkl. Snippet für AGENTS.md/CLAUDE.md |

## Warum Markdown statt Issue-Formulare

Agenten legen Issues per `gh` oder API an. Dabei werden YAML-Formulare nicht angewendet, und `gh issue create --template` lässt sich nicht mit `--body` kombinieren. Agenten lesen die Vorlage deshalb als Datei und füllen sie selbst aus. Markdown-Vorlagen funktionieren auf beiden Wegen (Web-Auswahl und Agent).

## Labels

Typ (`feature`, `bug`, `chore`), Priorität (`p0`, `p1`, `p2`) und `design` sind Labels, weil Issue Types nur für Organisationen verfügbar sind (hier: persönliches Konto).

1. **Hauptweg:** Agenten geben die Labels beim Anlegen mit: `gh issue create --label feature --label p1`.
2. **Sicherheitsnetz:** `agent-labels.yml` liest die Zeilen `Type:`, `Priority:`, `Design:` unter `## Metadata` bzw. das Präfix des PR-Titels (`feat:` → `feature`, `fix:` → `bug`, sonst `chore`) und setzt fehlende Labels nach. Nur hinzufügen, nur vorhandene Labels.

## Wichtig: Workflows werden nicht automatisch geteilt

Issue-/PR-Vorlagen aus diesem Repo gelten automatisch für alle Repos, die selbst keine haben. Workflows nicht: Pro Repo muss eine kleine Aufrufer-Datei liegen (`callers/agent-labels.yml` → `.github/workflows/agent-labels.yml`). Ein privates Repo darf einen wiederverwendbaren Workflow aus diesem öffentlichen Repo aufrufen.

Vorlagen dieses Repos gelten nur, solange das Repo keinen eigenen `.github/ISSUE_TEMPLATE`-Ordner (bzw. keine eigene PR-Vorlage) hat. Hat ein Repo eigene Vorlagen, diese entfernen oder angleichen.
