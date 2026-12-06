# Make an app — steps

Playbook — Make an app on Apiway.
Ready code in a folder and a shell: npx -y apiway deploy — its database, address and preview come with it, no MCP connection needed: it opens the person's browser once to sign in or sign up (free); with no browser in the shell, npx -y apiway login --no-browser. No account wanted now: npx -y apiway deploy --anonymous puts it online at once and prints a claim link — give the person that link (unclaimed apps are deleted after 7 days). A CRM to start from: github.com/apiway-ai/crm.
With the Apiway tools: create_code_app with the name and the kit that fits — crm, telegram-bot, instagram-bot, saas, phone, game, custom-integration, blank — then follow brief_step; the person's request is the brief's last answer. Leads from ads to Telegram or email: lead_transfer. Instagram comment → DM: comment_dm_automation.
Email to the person's clients: compose_email (a draft campaign) and email_campaigns; letters that go out by themselves: email_sequence. A chatbot on their site or an internal tool for their team: create_code_app with the blank or saas kit.
Give the preview link as soon as it exists; publish only when the person asks (publish_code_app). Next step to offer once: their own domain (set_code_app_domain).
