# News Digest

Collects technology and AI news from 14 RSS feeds, summarizes each article in Indonesian and sends it to Telegram.

## Problem

Following many sites by hand takes time, and most articles are long and in English.

## Flow

```mermaid
flowchart TD
    A[14 RSS feeds] --> B[Normalize item and build article key]
    B --> C{Claim article in SQLite}
    C -- already handled --> X[Stop]
    C -- claimed --> D{RSS text long enough?}
    D -- yes --> G[Validate article text]
    D -- no --> E[Fetch and extract the page]
    E -- ok --> G
    E -- failed --> F[Jina Reader fallback]
    F --> G
    G --> H[AI summary]
    H --> I{Summary passes checks?}
    I -- no --> X
    I -- yes --> J[Mark as sending]
    J --> K[Send to Telegram]
    K --> L[Mark as sent]
```
![Workflow in n8n](images/workflow.jpg)

<table>
  <tr>
    <td align="center" valign="top">
      <img src="images/telegram.jpeg" alt="Telegram notification" width="300"><br>
      Telegram notification
    </td>
  </tr>
</table>

## How it works

1. RSS triggers poll each feed every minute. One general hardware feed is filtered to GPU news.
2. Each item gets a key from its source and GUID (or URL).
3. The key is claimed in SQLite, so the same article is not processed twice.
4. If the feed text is shorter than 500 characters, the workflow fetches the page. Jina Reader is the fallback.
5. The model writes a summary of at most 150 words, using only the article text.
6. The summary is checked for length, paragraph count and at least one name from the source.
7. The message is sent to Telegram and recorded in the database.

## Nodes and technologies

- **n8n nodes:** RSS Feed Trigger, HTTP Request, Code, IF, Merge, AI Agent, OpenAI Chat Model, SQLite, Telegram
- **Technologies:** JavaScript, SQLite, Jina Reader, 9Router (OpenAI-compatible), Telegram Bot API

## Design decisions

- **Claim before processing:** duplicates are blocked before any model call is made.
- **Validate before sending:** a weak or oversized summary is dropped instead of sent.
- **Mark before sending:** if the send result is unknown, the article is not sent again. A missed message is preferred over a duplicate.

## Limitations

- There is no dedicated retry job, so a failed article may never be sent.
- The name check is a simple heuristic and does not verify facts.
- Page extraction depends on each site's HTML and can break when a site changes.

[Back to all projects](../../README.md)
