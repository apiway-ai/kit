# Apiway agent skills

Agent skills for Claude Code, Codex, ChatGPT and Cursor: build and host websites, apps, CRMs and bots, edit reels and YouTube videos, generate images and video.

## Install

Claude Code:

```
/plugin marketplace add apiway-ai/kit
/plugin install apiway-kit
```

Then type /mcp, choose apiway → Authenticate, sign in or sign up (free) and press “Allow”. A new session sees the tools.

Any agent with a shell: copy `skills/*` into its skills folder (`~/.claude/skills/`, `~/.codex/skills/`, `~/.cursor/skills/`) and add the MCP server:

```
claude mcp add --transport http apiway https://apiway.ai/api/mcp
```

ChatGPT or Claude in the browser: ask the agent to read https://apiway.ai/kit/install and follow it.

Steps for an agent: [AGENTS.md](AGENTS.md). Machine-readable list: [skills.json](skills.json).

An Apiway account (free to start, needed for the steps marked "Apiway MCP"): https://apiway.ai/go/kit/readme?to=/login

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

## Apps

What a skill calls to do the work. Needs the Apiway MCP server.

| App | Call | Does | Open code |
| --- | --- | --- | --- |
| Website | `submit_app_brief` | A website, landing page, portfolio, redesign, event page or presentation, hosted on its own address and domain. | [apiway-ai/website](https://github.com/apiway-ai/website) |
| CRM | `create_code_app (kit "crm") → brief_step` | Clients, deals and requests in one app with its database. | [apiway-ai/crm](https://github.com/apiway-ai/crm) |
| SaaS | `create_code_app (kit "saas") → brief_step` | A product with sign-in and payments. | [apiway-ai/saas-starter](https://github.com/apiway-ai/saas-starter) |
| Telegram bot | `create_code_app (kit "telegram-bot") → brief_step` | A bot that answers clients and takes orders. | [apiway-ai/telegram-bot](https://github.com/apiway-ai/telegram-bot) |
| Instagram bot | `create_code_app (kit "instagram-bot") → brief_step` | Replies in Instagram DMs. | [apiway-ai/instagram-bot](https://github.com/apiway-ai/instagram-bot) |
| Phone app | `create_code_app (kit "phone") → brief_step` | An app for phones. | [apiway-ai/phone-app](https://github.com/apiway-ai/phone-app) |
| Browser game | `create_code_app (kit "game") → brief_step` | A game anyone plays by a link. | [apiway-ai/browser-game](https://github.com/apiway-ai/browser-game) |
| Integration | `create_code_app (kit "custom-integration") → brief_step` | Data flowing between services. | [apiway-ai/integration](https://github.com/apiway-ai/integration) |
| Your own code | `create_code_app (kit "blank") → brief_step` | Ready code hosted with a database; from a shell: npx -y apiway deploy. |  |
| Apiway Reels | `install_app("Apiway Reels <request>")` | Edits a video on Apiway's server: a vertical reel, or a horizontal 1920×1080 video with "wide"; upload up to 500 MB by a link. |  |
| Apiway Product Scroll | `install_app("Apiway Product Scroll <request>")` | A scroll animation or scroll video animation website, published or embedded: Apiway makes the video from photos and plays it smoothly on scroll. |  |
| Apiway AI Photo Search | `install_app("Apiway AI Photo Search <request>")` | Finds a person in a photo set, sorts by people, picks the best shots. |  |
| Apiway AI Cleaner | `install_app("Apiway AI Cleaner")` | Finds what fills a disk and deletes what the person agrees to; runs on their computer. |  |
| Apiway Google Drive upload | `install_app("Apiway Google Drive upload <request>")` | Puts files into the person's Google Drive. |  |
| Apiway Game Assets | `install_app("Apiway Game Assets <request>")` | 3D models for a game. |  |
| Image generation | `generate_image` | A picture from a description. |  |
| Photoshoot from one photo | `photoshoot_from_image` | New shots of a product or a person from one photo. |  |
| Presentations | `make_presentation` | A deck with a link. |  |
| Video generation | `generate_video` | A clip from a description or a photo (Kling, Seedance, Veo). |  |
| Reel from photos | `generate_reel` | A reel with music from several photos. |  |
| Lead Transfer | `lead_transfer` | Leads from Meta, TikTok or a webhook to Google Sheets, Telegram, WhatsApp or SMS. |  |
| Comment → DM | `comment_dm_automation` | A word in the comments sends a DM. |  |
| Email campaigns | `compose_email` | A campaign in the person's brand, sent to their list. |  |

Each skill folder has `SKILL.md` (when to use it) and `RECIPE.md` (the steps). The same steps are served at `https://apiway.ai/kit/r/<id>` and by the MCP tool `load_skill`; this repository syncs from there every hour.

## Data and security

Data: these files contain no code that runs. Steps that need hosting or generation call Apiway's MCP server (apiway.ai) after the person signs in through the official OAuth window; the person's files go only there. Privacy policy: https://apiway.ai/legal/privacy-policy.

Report a problem: [SECURITY.md](SECURITY.md). License: MIT.
