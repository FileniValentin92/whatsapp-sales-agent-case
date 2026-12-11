# WhatsApp sales agent for e-commerce

**Case study.** Source code, prompts and customer data are private.

## The problem

A home-decor e-commerce brand gets most of its questions on WhatsApp: which product fits, does it use batteries, how much is shipping. Answering by hand is slow, and sales are lost at night and on weekends.

## What the agent does

- Recommends products and kits, answers simple questions and builds a payment link from the online store.
- Detects when the payment comes in, reminds about pending orders and tries to recover abandoned carts (two messages at most).
- **Hands off to a human** for anything it doesn't know, complaints or returns, through a control number with commands to pause, resume and close chats.

## What it never does

Invent prices, stock or discounts that aren't live in the store; ask for bank transfers; pressure the customer or make up urgency. These limits are written down and checked by tests.

## Design

```
Customer (WhatsApp) -> Meta Cloud API -> webhook (signature required, dedupe, buffer)
                                            |
                                    Agent: Claude with tools
                         (search products, view product, escalate to human)
                                            |
        local store (SQLite)  |  human handoff  |  scheduled jobs  |  admin panel + Google Sheets
```

- **Reuse what works.** It is built from a retail bot already running in production for another business, removing the parts this store doesn't need (wholesale, bank transfers). Less code, fewer places to break.
- **One lock per phone number**, shared by the webhook and the resume flow, so two replies never collide.
- **Admin panel** (login, CSRF protection, escaped templates) to read chats and see orders to prepare.

## How it is verified

- 28 test files (~480 tests) that run offline, without calling any external API.
- Branches only; merging to `main` deploys, and I approve every merge.
- Secrets live only in the hosting provider's variables, never in the repo.

## Stack

Python · FastAPI · Anthropic Claude (tool use) · Meta WhatsApp Cloud API · Tiendanube API · SQLite · Google Sheets and Drive · Railway.
