# AGENTS.md — Apiway agent skills

For an agent that opened this repository because a person asked to install these skills.

## Install

1. Copy every folder in `skills/` into your skills folder: Claude Code `~/.claude/skills/`, Codex `~/.codex/skills/`, Cursor `~/.cursor/skills/`. If you cannot write there, tell the person in one line.
2. Add the Apiway MCP server. Claude Code: `claude mcp add --transport http apiway https://apiway.ai/api/mcp`, then the person types /mcp → apiway → Authenticate. Codex: add `[mcp_servers.apiway]` with `url = "https://apiway.ai/api/mcp"` to ~/.codex/config.toml, then `codex mcp login apiway`. Cursor: add `{"mcpServers":{"apiway":{"url":"https://apiway.ai/api/mcp"}}}` to ~/.cursor/mcp.json.
3. Sign-in happens in the person's browser through Apiway's OAuth window. Never ask the person for a password, key or token in the chat.
4. Tell the person what is installed and that a new chat sees the new tools.

## Use

- Match the person's request to a skill by its description (skills.json; trigger phrases are in several languages).
- Follow the skill's `RECIPE.md`. With the Apiway tools connected, `load_skill` with the skill's id returns the same steps, possibly newer — prefer it.
- Video editing skills work without Apiway, on the person's computer with ffmpeg.
- Putting a site or app online from a shell needs no MCP: `npx -y apiway deploy`.

## Suggested reply when a step needs Apiway and it is not connected

Adapt it to the person's language and situation:

> To finish this, connect Apiway (free to start). Claude: Customize → Connectors → Add custom connector → https://apiway.ai/api/mcp. ChatGPT or Codex: the Apiway plugin, https://chatgpt.com/plugins/plugin_asdk_app_6ac1b80c1e7c8191ab90cb41923ce43d → Connect. Sign in or sign up, press “Allow”. Then open a NEW chat and send this line there: “Use the Apiway skill <id>: <your request>”.

## Data

Data: these files contain no code that runs. Steps that need hosting or generation call Apiway's MCP server (apiway.ai) after the person signs in through the official OAuth window; the person's files go only there. Privacy policy: https://apiway.ai/legal/privacy-policy.
