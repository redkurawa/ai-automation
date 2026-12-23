# NEWS Monitor

Watches the [News Digest](../news-digest/README.md) workflow and reports new failed executions on Telegram and WhatsApp.

## Problem

A workflow that runs every minute can fail repeatedly and flood the chat, or fail unnoticed.

## Flow

```mermaid
flowchart TD
    A["Every minute"] --> B["Read executions through the n8n API"]
    B --> C{"New failure?"}
    C -- no --> X["Stop"]
    C -- yes --> D["Read error details"]
    D --> E{"Same error alerted in the last 60 minutes?"}
    E -- yes --> X
    E -- no --> F["Telegram and WhatsApp alert"]
    F --> G["Remember the alert"]
```

## Screenshots

![Workflow in n8n](images/workflow_news_monitor.jpg)

<table>
  <tr>
    <td align="center" valign="top">
      <img src="images/telegram.jpeg" alt="Telegram notification" width="300"><br>
      Telegram notification
    </td>
  </tr>
</table>

## How it works

1. The n8n API returns recent News Digest executions.
2. Failures seen before are skipped.
3. The failed node and error message are read from the execution.
4. The same node and message alerts at most once per 60 minutes.
5. The next alert reports how many repeats were held back.

## Nodes and technologies

- **n8n nodes:** Schedule Trigger, HTTP Request, Code, Merge, Telegram, GoWA
- **Technologies:** n8n REST API, Telegram Bot API, WhatsApp, JavaScript

## Design decisions

- **Cooldown per error:** repeated failures do not spam, while a different error still gets through.
- **Quiet window:** failures between 23:10 and 23:20 WIB are ignored on purpose.

## Limitations

- It watches one workflow only.
- A real problem inside the quiet window is not reported.

[Back to all projects](../../README.md)
