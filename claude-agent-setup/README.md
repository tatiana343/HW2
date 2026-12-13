# Nastavení mého kódovacího agenta (Claude Code)

Agent: **Claude Code** (desktop aplikace, Windows). Bez pluginů a marketplace –
vše je v běžných souborech v repozitáři, stačí je zkopírovat do projektu.

## Struktura

```
.
├── CLAUDE.md                    # pravidla pro agenta v projektu
├── .mcp.json                    # MCP servery
└── .claude/
    ├── settings.json            # oprávnění (allow / ask / deny)
    ├── skills/
    │   ├── vykaz-prace/         # týdenní výkaz z commitů v GitLabu
    │   ├── commit-message/      # Conventional Commits z diffu
    │   └── mr-popis/            # popis merge requestu
    └── agents/
        ├── code-reviewer.md     # review změn (Sonnet, jen čte)
        ├── test-runner.md       # spustí testy, vrátí stručný výsledek (Haiku)
        └── docs-researcher.md   # dokumentace knihoven přes context7 (Haiku)
```

## MCP servery

| Server | K čemu | Kde je nastaven |
|---|---|---|
| **gitlab** | commity, MR, pipeline | `.mcp.json` (HTTP, URL přes `GITLAB_URL`) |
| **context7** | aktuální dokumentace knihoven | `.mcp.json` |
| Slack, Microsoft 365 (Outlook, Teams, SharePoint) | komunikace, maily, kalendář | konektory v účtu claude.ai – nejsou v repu |

Přihlášení k MCP serverům probíhá přes OAuth při prvním použití, v repu nejsou žádné tokeny.

## Skilly

- **vykaz-prace** – projde moje commity za týden a připraví tabulku výkazu (nic neodesílá).
- **commit-message** – z `git diff` napíše commit ve formátu Conventional Commits.
- **mr-popis** – připraví popis MR podle šablony; MR založí až po mém souhlasu.

## Subagenti

- **code-reviewer** – nezávislé review diffu, vrací nálezy podle závažnosti.
- **test-runner** – levný model, spustí lint + testy a vrátí jen podstatné, aby nezahlcoval kontext.
- **docs-researcher** – dohledá API knihovny ve správné verzi přes context7.

## Bezpečnost

- `settings.json` zakazuje čtení `.env` a `secrets/`, force-push a `rm -rf`.
- Push a zápisy do GitLabu (MR, komentáře) vyžadují potvrzení.

## Použití

Zkopíruj `CLAUDE.md`, `.mcp.json` a složku `.claude/` do kořene projektu
a spusť Claude Code. Skilly se volají např. `/commit-message`,
subagenti se spouští automaticky podle popisu nebo výslovně („použij code-reviewer“).
