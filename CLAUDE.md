# n8n Template Deployer

## What This Is

A workspace for deploying and lightly customizing pre-built n8n workflow templates. User describes what they want in natural language, Claude matches it to a template in `n8n-templates/`, and deploys it to the user's n8n instance via the n8n-mcp MCP server — preserving the filename as the workflow name.

## Layout

```
n8n-templates/       - Pre-built n8n workflow JSONs. Filename == workflow name in n8n.
n8n-input-examples/  - Sample webhook payloads for testing deployed workflows.
output-workflows/    - Exports / generated workflow artifacts.
.claude/skills/      - Project-scoped skills (deploy-template, n8n-* helpers).
.mcp.json            - MCP server config (n8n-mcp).
```

## Core Workflow

1. User says what they want ("I need an appointment setter").
2. `/deploy-template` skill matches intent to a template filename in `n8n-templates/`.
3. Skill deploys via `mcp__n8n-mcp__n8n_create_workflow`, using the filename (minus `.json`) as the workflow name — verbatim.
4. Optional: user asks to tweak or add nodes. Use `mcp__n8n-mcp__n8n_update_partial_workflow` for surgical edits.
5. Optional: test with a payload from `n8n-input-examples/`.

## Rules

- **Don't read template JSONs eagerly.** They can be large and will blow out the context window. Match by filename first. Only read the one template you're about to deploy.
- **Workflow name = filename (without `.json`).** Never rename on deploy. This is how we find workflows again later.
- **Adding new templates:** drop the JSON into `n8n-templates/` with a descriptive kebab-case filename (e.g. `lead-qualifier-hubspot.json`). The filename IS the discovery signal.
- **Don't invent workflows from scratch here.** If no template matches, say so — don't build one unless the user explicitly asks.

## Integrations

- **n8n-mcp MCP server** — reads/writes workflows on the connected n8n instance. Config in `.mcp.json`.
- **Template deploy skill** — `/deploy-template` (in `.claude/skills/`).
- Supporting n8n skills (`n8n-mcp-tools-expert`, `n8n-node-configuration`, `n8n-validation-expert`) stay loaded for the tweak/fix path. Others can be pruned if they add noise.
