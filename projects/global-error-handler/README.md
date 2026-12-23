# Global Error Handler

A shared error workflow that reports failures to Slack and suppresses repeated alerts. It is currently attached to News Digest and Lead Capture.

## Problem

Without throttling, one broken node can send the same alert every minute.

## Flow

```mermaid
flowchart TD
    A["Error Trigger"] --> B["Build key from workflow, node and message"]
    B --> C{"Sent in the last hour?"}
    C -- yes --> X["Stop"]
    C -- no --> D["Slack alert"]
    C -- no --> E{"RSS node?"}
    E -- yes --> F["Extra Telegram alert with feed URL"]
```

## Screenshots

<table width="100%">
  <tr>
    <td align="center" valign="top">
      <img src="images/workflow.jpg" alt="Global error handler workflow in n8n"><br>
      Global error handler workflow: catches unhandled execution failures from other n8n workflows and sends error alerts.
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/to_config.jpg" alt="Global error handler configuration in n8n workflow settings"><br>
      How to activate the global error handler: open workflow <strong>Settings</strong>, set <strong>Error Workflow</strong> to this handler workflow, and save.
    </td>
  </tr>
</table>

## How it works

1. n8n calls this workflow when an attached workflow fails.
2. A key is built from the workflow, node and error message.
3. SQLite records when that key was last sent.
4. A new or expired key sends a Slack alert.
5. RSS failures also send a Telegram message with the feed address.

## Nodes and technologies

- **n8n nodes:** Error Trigger, SQLite, Code, IF, Merge, Slack, Telegram
- **Technologies:** SQLite, Slack, Telegram Bot API, JavaScript

## Design decisions

- **Persistent throttle:** the limit is stored in SQLite, so it survives between executions.
- **Clear key:** only the same error from the same node is suppressed.

## Limitations

- Only workflows that select it as their error workflow are covered.
- News Digest failures can be reported both here and by NEWS Monitor.

[Back to all projects](../../README.md)
