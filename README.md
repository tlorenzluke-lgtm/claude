# claude

Dieses Repository dient zum Testen der Integration von [Claude Code](https://claude.com/claude-code) mit GitHub über die [Claude Code GitHub Action](https://github.com/anthropics/claude-code-action).

## Funktionsweise

Der Workflow [`.github/workflows/claude.yml`](.github/workflows/claude.yml) wird ausgelöst, wenn ein Kommentar erstellt wird, der `@claude` enthält:

- Kommentare in Issues und Pull Requests (`issue_comment`)
- Kommentare in Code-Reviews (`pull_request_review_comment`)

Claude analysiert die Anfrage, beantwortet Fragen oder nimmt Änderungen am Code vor und antwortet in einem Kommentar.

## Einrichtung

1. Das [Claude GitHub App](https://github.com/apps/claude) im Repository installieren.
2. Das Secret `CLAUDE_CODE_OAUTH_TOKEN` in den Repository-Einstellungen unter *Settings → Secrets and variables → Actions* anlegen.

## Verwendung

Einen Kommentar in einem Issue oder Pull Request mit `@claude` schreiben, zum Beispiel:

```
@claude erstelle bitte eine README.md
```

## Struktur

```
.
├── .github/
│   └── workflows/
│       └── claude.yml   # Workflow für Claude Code
└── README.md
```
