# InternReach: AI cold email outreach platform

I built InternReach to find my own internship. It imports a list of companies and contacts, sends personal emails in a daily window from a real Gmail account, follows up in the same thread, catches bounces, and uses an LLM to sort the replies and draft answers for me to approve.

It worked: the first campaign got a paid six month internship offer, and a startup founder replied asking about the tech behind the outreach itself.

> This repo is a write up. The code is private because it runs live campaigns.

## How it works

```mermaid
flowchart LR
    Import[CSV import<br/>companies and contacts, tiered] --> Queue[Send queue]
    Queue -->|weekday window,<br/>rate limited| SMTP[Gmail SMTP]
    SMTP --> Inbox[(Recipients)]
    Inbox --> IMAP[IMAP inbox sync]
    IMAP --> Bounce[Bounce detection<br/>and clean up]
    IMAP --> AI[LLM sorts each reply<br/>and drafts an answer]
    AI --> Me([I approve and send])
```

- **Campaigns** run from a server timer during a fixed weekday window, at a steady rate per minute, so the account behaves like a person and not a blast tool.
- **Follow ups**: up to 5, on a schedule you set (default: days 4, 8, 15, 22 and 30), each sent as a reply in the same Gmail thread.
- **Bounces** are detected from the inbox, the contact is marked, and the bounce mail is cleaned out of Gmail automatically.
- **Replies** go through five stages: new, classifying, classified, draft ready, and replied. The model sorts each reply, sets aside the irrelevant ones, and writes a draft that I edit and send.
- **Multiple users**, each with their own sender account, companies and inbox.

## Numbers from real use

| Campaign | Size | Result |
|---|---|---|
| My internship search (Aug 2026) | 624 first emails | about 10 real conversations, including a paid six month internship offer |
| Podcast guest invites | 549 sent | paused by choice |

**What the first campaign taught me:** 210 of the 624 emails bounced because the contact list was old. That led to automatic bounce detection and clean up, so dead addresses are dropped and never mailed again.

## Security

- Every dashboard and API route needs a signed session.
- The send and inbox triggers accept only the server's own timer or a secret from the server's settings, never a value hardcoded in the code.

## Stack

Next.js, TypeScript, Prisma with SQLite, Nodemailer (Gmail SMTP), IMAP, an OpenAI compatible LLM endpoint, JWT sessions, PM2 on a Linux VPS.

## Author

Aaditya Aggarwal
