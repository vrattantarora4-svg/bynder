# Bynder — Microsoft 365 Copilot branded connector (POC)

Agent Plugins 1.0 plugin for the **branded Bynder** connector. Graph Connectors Service (GCS) reads this repository
and keeps every tenant's Bynder connector in sync with it: commit a change to a skill or to the description in
`plugin.json`, and the next background sync publishes a new version of each tenant's Bynder package.

```
plugin.json                  name, description, Copilot extension (display name, developer, icon)
mcp.json                     MCP server (template; see below)
skills/<name>/SKILL.md       one folder per skill: frontmatter name (= folder) + description
com.microsoft.copilot/color.png
```

`mcp.json` holds a template URL. Bynder portals use per-customer domains, so each tenant keeps the MCP URL and
OAuth it entered when it created the connector; the sync only updates skills and the description.