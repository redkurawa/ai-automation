# Email Control Center

Watches two Gmail and two IMAP inboxes, sends an AI summary of each new email to Telegram, and lets me delete, reply or forward from the chat.

## Problem

Checking four inboxes separately is slow, and important messages are easy to miss.

## Flow

```mermaid
flowchart TD
    A["2 Gmail and 2 IMAP inboxes"] --> B["Keep only the newest text"]
    B --> C["AI summary"]
    C --> D["Telegram notification"]
    C --> W["WhatsApp alert for priority senders"]
    D --> E["Reply with /del, /re or /fw"]
    E --> F{"Valid command?"}
    F -- no --> G["Send usage help"]
    F -- yes --> H["Run action on the mailbox"]
    H --> I["Report success or failure"]
```
## Screenshots

<table>
  <tr>
    <td colspan="2" align="center" valign="top">
      <img src="images/workflow-incoming-email.jpg" alt="Workflow email masuk"><br>
      Contoh workflow: membaca email masuk via IMAP, membuat ringkasan, mengirim ke Telegram, serta memfilter pengirim tertentu untuk notifikasi WhatsApp
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center" valign="top">
      <img src="images/workflow-telegram-cmd.jpg" alt="Workflow perintah Telegram"><br>
      Contoh workflow: memproses perintah masuk dari Telegram (/del, /fw, atau /re)
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="images/telegram.jpg" alt="Notifikasi email masuk di Telegram" width="300"><br>
      Notifikasi email masuk di Telegram
    </td>
    <td width="50%" align="center" valign="top">
      <img src="images/del%20in%20action.jpg" alt="Perintah Telegram untuk memproses email masuk" width="300"><br>
      Perintah di Telegram untuk memproses email masuk
    </td>
  </tr>
</table>

## How it works

1. Triggers pick up new mail from each inbox.
2. Quoted reply history is removed before summarizing.
3. The model writes a short summary in the language of the email.
4. Telegram shows sender, subject, time and summary.
5. Replying to a notification with `/del`, `/re` or `/fw` runs that action on the original email.
6. Priority senders on one inbox also trigger a WhatsApp message.

## Nodes and technologies

- **n8n nodes:** Gmail Trigger, Gmail, Email Trigger (IMAP), IMAP, Better Send Email, Telegram Trigger, Telegram, GoWA, Basic LLM Chain, OpenAI Chat Model, Code, IF, Switch, Remove Duplicates
- **Technologies:** Gmail API, IMAP, SMTP, Telegram Bot API, WhatsApp, 9Router (OpenAI-compatible), JavaScript

## Design decisions

- **One chat only:** commands are accepted only from my own private Telegram chat.
- **Email is data:** the prompt tells the model to ignore instructions found inside an email.
- **Verify deletions:** the workflow checks the result before confirming that an email was moved to Trash.

## Limitations

- Forwarded emails do not include attachments.
- Email text is sent to an LLM router for summarizing.
- A stalled mail trigger is not always visible as an error.

[Back to all projects](../../README.md)
