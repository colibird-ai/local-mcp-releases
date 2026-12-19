# OpenAI plugin directory package

Source of the ZIP uploaded to https://platform.openai.com/plugins for the plugin "Colibird" (named "LMCP" until 1.2.4; OpenAI asks that the name not contain "MCP") (shared by ChatGPT and Codex). The ZIP is built from this folder plus files that already live in the repository:

```
.codex-plugin/plugin.json   # this folder
.mcp.json                   # this folder: the hosted MCP server
assets/logo.png             # repository root: assets/logo.png (512x512)
skills/<six skills>/        # this folder: skills/ (copies of the root skills/ that say "Colibird"; uploaded 1.2.5)
```

Skills in the package: `local-mcp-daily-brief`, `local-mcp-email-to-action`, `local-mcp-pdf-to-sheet`, `local-mcp-calendar`, `local-mcp-email`, `local-mcp-files`. `local-mcp-messages` and `local-mcp-teamchat` are left out on purpose: version 1.0.0 was rejected for relaying third-party integrations.

## Build

```bash
d=$(mktemp -d) && cp -R listings/openai/.codex-plugin listings/openai/.mcp.json "$d"/ \
  && mkdir -p "$d/assets" "$d/skills" && cp assets/logo.png "$d/assets/" \
  && cp -R listings/openai/skills/. "$d/skills/" \
  && (cd "$d" && zip -q -r -X lmcp-openai.zip .codex-plugin .mcp.json assets skills) && echo "$d/lmcp-openai.zip"
```

## What the portal checks on upload (learned on 2026-10-09)

- Bump `version` in `plugin.json` on every upload; `name` is `lmcp-app`, the package name of the published Colibird plugin (the old "LMCP" plugin is a different one, still published: do not touch it).
- The package must declare the plugin's existing MCP (`mcpServers` → `.mcp.json`, same URL). Without it: "This package omits the plugin's existing MCP". The ZIP that "Download release ZIP" returns does not include that declaration, nor the icon or skills.
- An icon is required (`interface.logo` / `interface.composerIcon`).
- Only one review can be active: "Cancel review" before uploading a new version.
- Since 1.2.5 the review test cases and the demo video URL go in the ZIP (`extensions.com.openai.review` in `plugin.json`); reviewer credentials stay in the dashboard.
- "Submit for review" asks the developer to tick six legal attestations; the account owner does that.
