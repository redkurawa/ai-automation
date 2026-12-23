# IMAP Monitor

Checks that two mail servers can be reached and reports outages and recovery on Telegram.

## Problem

When a mail connection fails silently, new email stops arriving without anyone noticing.

## Flow

```mermaid
flowchart TD
    A["Every 5 minutes"] --> B["Check server A"]
    B --> C["Check server B"]
    C --> D["Compare with previous state"]
    D --> E{"Failed twice in a row, or recovered?"}
    E -- yes --> F["Telegram message"]
    E -- no --> G["Stay quiet"]
```

## How it works

1. A schedule runs every 5 minutes.
2. Each server is asked for the status of its inbox.
3. After 2 consecutive failures, one outage alert is sent.
4. When the server answers again, a recovery message is sent.

## Nodes and technologies

- **n8n nodes:** Schedule Trigger, IMAP, Code, Telegram
- **Technologies:** IMAP, Telegram Bot API, JavaScript

## Design decisions

- **Two failures before alerting:** short network glitches do not raise alarms.
- **One alert per outage:** the state is remembered between runs.

## Limitations

- It checks the connection, not whether the mail trigger in another workflow is still receiving.
- An outage is reported after about 5 to 10 minutes.

[Back to all projects](../../README.md)
