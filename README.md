# Arklex Platform documentation

This repository contains the user-facing documentation for Arklex Platform, built with [Mintlify](https://mintlify.com).

## Local development

```bash
npm i -g mint
mint dev
```

Preview runs at `http://localhost:3000`.

## Structure

| File / folder | Purpose |
|---|---|
| `docs.json` | Site navigation, theme, and the redirect from the site root to the overview |
| `overview.mdx` | Product overview |
| `quickstart.mdx` | Getting started guide |
| `agents.mdx` | Connecting and managing agents, including UI agents, scenario photos, and agent images |
| `scenarios.mdx` | Scenario groups, the persona library, assertions, images, and building scenarios |
| `simulations.mdx` | Running simulations |
| `evaluations.mdx` | Scoring with evaluations |
| `annotations.mdx` | Human annotation and calibration |
| `knowledge.mdx` | Knowledge base management |
| `metrics.mdx` | Built-in and custom metrics |
| `settings.mdx` | Profile, team, API keys, usage, and billing |
| `api.mdx` | API overview |
| `tool-tracing.mdx` | Capturing tool calls with OpenTelemetry |
| `mcp-servers.mdx` | MCP servers |
| `faq.mdx` | Frequently asked questions |
| `limits.mdx` | Size, count, and rate limits |
| `support.mdx` | Contact and support |
| `snippets/limits.mdx` | Limit values shared by `limits.mdx` and the feature pages |
| `drafts/` | Unpublished pages (ignored by Mintlify) |
| `images/` | Screenshots and diagrams |
| `videos/` | Quickstart walkthrough videos |
