# AI Automation

A collection of n8n workflows I run for email handling, news summaries, lead processing and monitoring. They run on a self-hosted n8n instance. Some use an LLM; others are rule-based.

## Automation

| Project | What it does | Uses AI |
| --- | --- | --- |
| [Email Control Center](projects/email-control-center/README.md) | Watches 4 inboxes and lets me manage them from Telegram, with AI summaries | Yes |
| [News Digest](projects/news-digest/README.md) | Summarizes RSS news into Indonesian and sends it to Telegram | Yes |
| [Lead Capture (demo)](projects/lead-capture/README.md) | Scores leads from a webhook or email, assigns them and saves them to Airtable | No |
| [WhatsApp Auto-Reply](projects/whatsapp-auto-reply/README.md) | Replies to WhatsApp greetings based on rules | No |

## Monitoring and reliability

| Project | What it does |
| --- | --- |
| [IMAP Monitor](projects/imap-monitor/README.md) | Checks two mail servers every 5 minutes and reports outages and recovery |
| [NEWS Monitor](projects/news-monitor/README.md) | Checks for failed News Digest executions every minute |
| [Global Error Handler](projects/global-error-handler/README.md) | Catches workflow errors and suppresses repeated alerts |

## Stack

n8n · JavaScript · SQLite · Redis · Telegram · WhatsApp (GoWA) · Gmail and IMAP · Airtable · Slack · OpenAI-compatible LLM router (9Router)
