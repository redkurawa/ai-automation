# WhatsApp Auto-Reply

Replies to Indonesian greetings on WhatsApp using fixed rules. It does not use an AI model.

## Problem

Greetings in private and group chats often go unanswered during busy hours.

## Flow

```mermaid
flowchart TD
    A["GoWA webhook"] --> B["Classify the message"]
    B --> C{"Should reply?"}
    C -- no --> X["Stop"]
    C -- yes --> D{"Chat lock free in Redis?"}
    D -- no --> X
    D -- yes --> E["Wait 2 to 3 minutes"]
    E --> F["Send reply"]
    F --> G["Release lock"]
```
## Screenshots

![Workflow in n8n](images/workflow.jpg)

<table>
  <tr>
    <td align="center" valign="top">
      <img src="images/telegram.jpeg" alt="WhatsApp auto-reply greeting and prayer based on server time" width="300"><br>
      WhatsApp auto-reply workflow: when someone sends a greeting like "Selamat petang", n8n replies with a time-aware greeting and a prayer/blessing based on the server clock (e.g., "Selamat malam! Semoga keluarga Anda selalu diberi perlindungan dan keberkahan." in the screenshot).
    </td>
  </tr>
</table>
## How it works

1. GoWA sends each incoming message to a webhook.
2. Own messages, delivery events and messages that mention me are ignored.
3. Group rules limit how often a greeting is answered.
4. A reply is picked from a list of variations for the time of day.
5. A Redis lock prevents several replies to the same chat at once.

## Nodes and technologies

- **n8n nodes:** Webhook, Data Table, Redis, Code, IF, Wait, GoWA
- **Technologies:** GoWA, Redis, n8n Data Tables, JavaScript

## Design decisions

- **Rules, not AI:** replies stay predictable.
- **Delayed replies:** a short random delay avoids an instant, robotic answer.
- **Limits per group:** group chats are not flooded.

## Limitations

- Only a fixed list of greetings is recognized.
- Other messages get no reply.

[Back to all projects](../../README.md)
