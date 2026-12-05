# Apiway agent skills

Agent skills for Claude Code, Codex, ChatGPT and Cursor: build and host websites, apps, CRMs and bots, edit reels and YouTube videos, generate images and video.

## Install

Claude Code:

```
/plugin marketplace add apiway-ai/kit
/plugin install apiway-kit
```

Any agent with a shell: copy `skills/*` into its skills folder (`~/.claude/skills/`, `~/.codex/skills/`, `~/.cursor/skills/`) and add the MCP server:

```
claude mcp add --transport http apiway https://apiway.ai/api/mcp
```

ChatGPT or Claude in the browser: ask the agent to read https://apiway.ai/kit/install and follow it.

Steps for an agent: [AGENTS.md](AGENTS.md). Machine-readable list: [skills.json](skills.json).

## Skills

| Skill | Does | Runs on |
| --- | --- | --- |
| `apiway-reels-editor` | pick the best take; cut pauses; cut “um” and filler words; add captions | your computer (ffmpeg); optional Apiway server |
| `apiway-video-editor` | join takes into one cut; cut pauses and “um”; blur private data; add titles and chapters | your computer (ffmpeg); optional Apiway server |
| `apiway-web-designer` | make a website for your business; make a landing page; redesign my site; make a portfolio | Apiway MCP |
| `apiway-developer` | build a CRM for your clients; launch a Telegram bot that takes orders; auto-reply in Instagram DMs; send ad leads to Telegram | Apiway MCP |
| `apiway-designer` | make a picture from a description; shoot your product from one photo; design banners and ads; design a logo | Apiway MCP |
| `apiway-videographer` | make a video ad for a product; animate a photo; make a clip from a description; turn photos into a reel | Apiway MCP |
| `apiway-it-helper` | find what eats your disk; delete duplicates; clear caches; tidy old downloads | Apiway MCP |
| `apiway-photo-editor` | find me in my photos; sort photos by people; keep the best shots; find photos of one person | Apiway MCP |

Each skill folder has `SKILL.md` (when to use it) and `RECIPE.md` (the steps). The same steps are served at `https://apiway.ai/kit/r/<id>` and by the MCP tool `load_skill`; this repository syncs from there every hour.

## Data and security

Data: these files contain no code that runs. Steps that need hosting or generation call Apiway's MCP server (apiway.ai) after the person signs in through the official OAuth window; the person's files go only there. Privacy policy: https://apiway.ai/legal/privacy-policy.

Report a problem: [SECURITY.md](SECURITY.md). License: MIT.
