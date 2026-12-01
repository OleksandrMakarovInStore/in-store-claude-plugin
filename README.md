# IN-STORE

Work with your IN-STORE marketing cabinet (STOREKEEPER) from a conversation with Claude.

IN-STORE is a marketing and automation platform for businesses: it plans, writes and publishes your content and
reports on the results. This plugin gives Claude the IN-STORE connector and a skill that teaches it how the cabinet
works, so you can run your marketing by asking.

## What you can ask

- "What is waiting for my approval this week?"
- "Approve the post about winter tires for Tuesday at 10:00."
- "Ask the writer to make the headline shorter."
- "Add a new idea: five questions clients ask before their first visit."
- "How did my website do in the last 28 days?"
- "What did my competitors post this week, and what changed on their websites?"
- "Open a support ticket: the logo on my last post is blurry."

## What is inside

- **Connector** `in-store` (`https://in-store.ca/api/mcp`): the tools of your own IN-STORE account. You sign in once
  with your IN-STORE login and choose whether Claude may only read or also make the changes you ask for.
- **Skill** `storekeeper`: which tool answers which request, how confirmations work and what stays in the web cabinet.

The plugin contains no code that runs on your computer: only this description, the skill text and the address of the
connector.

## How changes are made

Every tool that changes something first returns a preview of exactly what it would do. Nothing changes until you say
yes. Publishing a post at once, e-mails and texts to other people, and showing your billing status or invoices need
your yes twice. Payments, card details, checkout and plan changes are never available through the connector: they stay
in the web cabinet. In Claude the connector does not make new pictures, videos or audio with AI.

## Requirements

An IN-STORE account (https://in-store.ca). Administrators of an IN-STORE workspace get the administration tools for
the clients in their scope; a client sees only its own account.

## Data

When you ask Claude to do something in IN-STORE, the request and the data it needs go between Claude and your IN-STORE
account at in-store.ca over HTTPS. The plugin stores nothing itself and sends data nowhere else. IN-STORE keeps, for 90
days, which tool was used, when and whether it worked; it does not keep your conversation. You can see and revoke the
connection at any time in your cabinet under Settings > AI agents.

- Privacy policy: https://in-store.ca/privacy-policy
- Help: https://in-store.ca/help/ai-assistants
- Support: support@in-store.ca
