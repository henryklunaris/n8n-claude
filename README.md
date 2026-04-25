# n8n Template Deployer

Natural-language deploys of pre-built n8n workflows, straight from Claude Code.

Tell Claude what you want ("appointment setter", "lead qualifier", etc.), it matches your request to a template in `n8n-templates/`, strips the baked-in credentials, and pushes it live to your n8n instance via the n8n-mcp MCP server. You then re-link credentials in the n8n UI and activate.

## Usage

1. Open the project in Claude Code.
2. Type `/deploy-template`.
3. Answer the one question it asks.
4. Open the deployed workflow in n8n, hook up credentials on the flagged nodes, and activate.

## Layout

```
n8n-templates/       Pre-built workflow JSONs. Filename == workflow name in n8n.
n8n-input-examples/  Sample webhook payloads to test deployed workflows.
.claude/skills/      /deploy-template + n8n helper skills.
.mcp.json            n8n-mcp MCP server config.
```

## Adding a template

Drop a workflow export into `n8n-templates/` with a descriptive kebab-case filename (e.g. `lead-qualifier-hubspot.json`). The filename is the discovery signal, so name it after what it does.

## Requirements

- Claude Code
- An n8n instance reachable via the n8n-mcp MCP server (see `.mcp.json`)

---

## Credits

The `n8n-*` skills in `.claude/skills/` and their evaluations, along with the n8n-mcp MCP server, are the work of [Romuald Członkowski](https://github.com/czlonkowski) — see [czlonkowski/n8n-skills](https://github.com/czlonkowski/n8n-skills) and [czlonkowski/n8n-mcp](https://github.com/czlonkowski/n8n-mcp). This repo just layers a template-deploy workflow on top.
