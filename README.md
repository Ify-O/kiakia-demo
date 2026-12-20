# Kiakia

**Faster replies. Every customer a priority.**

Kiakia is a customer inbox for small businesses that sell through chat. Messages from every
platform land in one place, the customers who have waited longest or matter most come first, and
replies go out from one screen.

**[Try the live demo](https://ify-o.github.io/kiakia-demo/)** (runs in your browser, made-up customers, nothing is sent to anyone).

The product's source code is private. This repository holds the public demo and this write-up.

![Dashboard](screenshots/dashboard-light.png)

## What it does

- **One inbox.** Telegram and email are connected today. The demo also shows WhatsApp, Instagram,
  Messenger and TikTok conversations, so you can see how a business with more platforms would use it.
- **Who's waiting, most important first.** A triage step sorts waiting chats by priority and topic
  (enquiry, order, complaint) and suggests a reply. It uses Claude when an API key is set, and simple
  rules otherwise. A person always decides what is sent: suggested replies with gaps like
  `[price]` can't be sent until the gap is filled.
- **Dashboard.** Customers waiting now, longest wait, response rate, typical time to first reply,
  messages by platform and what customers write about, by period.
- **Customers and consent.** Details are saved only after the customer says yes, with the
  message as proof. Customers can stop offers, have their details erased, or be forgotten entirely.
  The offers list exports to Excel, CSV or a Google Ads Customer Match file, and only ever includes
  customers who said yes to offers.
- **Team accounts.** Everyone signs in with their own password and an authenticator app, with
  recovery codes for a lost phone. Roles: *Admin*, *Sales representative* and *Customer service*.
  Staff see and answer everything, but downloading customer lists and deleting customer data need
  an admin's permission: they press *Request access*, and an admin allows it once or always.
- **AI assistant access (MCP).** An AI assistant can read waiting chats and propose a reply, which
  waits in Kiakia for a person to send. It can never send messages itself.

| Inbox | Customers |
| --- | --- |
| ![Inbox](screenshots/inbox-light.png) | ![Customers](screenshots/customers-light.png) |
| **By platform** | **Dark mode** |
| ![By platform](screenshots/platforms-light.png) | ![Dashboard in dark mode](screenshots/dashboard-dark.png) |

## How it's built

- **Contract first.** The API is described in an OpenAPI 3.1 file before any code is written.
  The web app's types are generated from it, so the screens can't call anything the contract
  doesn't define, and the server is checked against it by property-based fuzzing (Schemathesis).
- **Clean architecture.** Business rules (domain), use cases (application) and the outside world
  (database, Telegram, email, Claude, encryption) are separate layers, joined in one place. Swapping
  the database or a messaging platform doesn't touch the rules.
- **Decisions written down.** Each significant choice has a short decision record (17 so far):
  error format, pagination, idempotent replies, consent, encryption, sign-in, roles and more.
- **Tested.** Unit, integration (real PostgreSQL) and contract tests on every change in CI, plus
  linting and strict type checks on both the Python and TypeScript sides.

### Security and privacy

- Customer details and staff emails are encrypted in the database (AES-GCM), with keyed hashes
  for lookups, so a copy of the database alone doesn't reveal them.
- Passwords are hashed with scrypt; sign-in also needs a 6-digit authenticator code (TOTP).
  Sessions live in HttpOnly, SameSite=Strict cookies and end after inactivity. Repeated wrong
  tries pause an account.
- Every API call needs a signed-in person, and calls from other websites are refused.
  Sign-ins, replies, exports, deletions and permission changes go to an audit log, without
  personal data.
- The app connects to the database with a least-privilege role; logs redact customer details.

## Tech stack

| Area | Tools |
| --- | --- |
| Backend | Python 3.12, FastAPI, Pydantic, psycopg 3, Alembic |
| Database | PostgreSQL |
| Frontend | React 19, TypeScript, Vite, openapi-fetch, openapi-typescript, Lucide icons |
| AI | Claude (Anthropic API) for triage and suggested replies, with a rule-based fallback; an MCP server for AI assistants |
| Messaging | Telegram Bot API, email (IMAP and SMTP) |
| Quality | pytest, Schemathesis, Vitest, Ruff, mypy, GitHub Actions |
| Design | Plus Jakarta Sans and Inter, a navy and teal palette, light and dark modes |

## About this demo

The demo is the real web app built in a special mode: instead of a server, a small stand-in in the
browser answers with recorded data from Kiakia's demo database. Every customer and message in it is
made up. Replies and changes you make stay in your browser tab and disappear when you reload.
Admin-only pages such as the Team page are not part of the demo.
