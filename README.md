<p align="center">
  <img src="favicon.svg" width="56" alt="Kiakia logo">
</p>

<h1 align="center">Kiakia</h1>

<p align="center">
  <b>Faster replies. Every customer a priority.</b><br>
  A customer inbox for small businesses that sell through chat.
</p>

<p align="center">
  <a href="https://ify-o.github.io/kiakia-demo/"><b>Try the live demo</b></a>
</p>

![Kiakia dashboard](screenshots/dashboard-light.png)

---

## The problem

Small businesses get customer messages on Telegram, WhatsApp, Instagram, email and more.
Messages get missed, people wait too long, and nobody knows who to answer first.

## What Kiakia does

**1. Brings every chat into one inbox.**
Telegram and email are connected today. The demo also shows WhatsApp, Instagram, Messenger and
TikTok chats.

**2. Shows who to answer first.**
Waiting chats are sorted by importance and topic (enquiry, order, complaint), with a suggested reply.

**3. Keeps a person in charge.**
Suggestions are only drafts. Nothing is sent until someone presses Send, and gaps like `[price]`
must be filled in first.

**4. Shows how the team is doing.**
Customers waiting now, longest wait, response rate, time to first reply, and messages by platform.

**5. Respects customers' choices.**
Contact details are saved only after the customer says yes. They can stop offers, have their
details erased, or be forgotten completely.

**6. Gives every team member their own sign-in.**
Each person signs in with a password and an authenticator app. Roles are *Admin*,
*Sales representative* and *Customer service*. Staff ask an admin before downloading customer
lists or deleting customer data.

## Screens

| Inbox | Customers |
| --- | --- |
| ![Inbox](screenshots/inbox-light.png) | ![Customers](screenshots/customers-light.png) |

| By platform | Dark mode |
| --- | --- |
| ![By platform](screenshots/platforms-light.png) | ![Dark mode](screenshots/dashboard-dark.png) |

---

## How it's built

- **Contract first.** The API is written down in OpenAPI before the code. The web app's types
  come from it, and automated tests check the server always matches it.
- **Clean layers.** Business rules, use cases and outside services (database, Telegram, email,
  AI) are kept apart, so one part can change without breaking the rest.
- **Decisions on record.** 17 short decision records explain the main choices.
- **Tested on every change.** Unit, database and contract tests, plus linting and type checks,
  run automatically on GitHub.

## Security and privacy

- Customer details are encrypted in the database.
- Passwords are securely hashed, and signing in also needs an authenticator code.
- Every action needs a signed-in person, and requests from other websites are refused.
- Sign-ins, replies, downloads, deletions and permission changes are logged, without personal data.

## Tech stack

| Area | Tools |
| --- | --- |
| Backend | Python 3.12, FastAPI, PostgreSQL, Alembic |
| Frontend | React 19, TypeScript, Vite |
| AI | Claude for sorting chats and suggesting replies (simple rules as a fallback), MCP for AI assistants |
| Messaging | Telegram Bot API, email |
| Quality | pytest, Schemathesis, Vitest, Ruff, mypy, GitHub Actions |

---

## Future plans

What we're working towards, in order. Nothing here is built yet.

**Next: run it securely in the cloud**

1. **Move to the cloud.** One central Kiakia on AWS in the EU, so it works without a laptop being on.
2. **Approved laptops only.** Only laptops the admin approves can reach Kiakia, and access can be removed in one click.
3. **Encrypt message texts too.** Messages join customer details in being encrypted, with the master key kept in a secure key vault.

**Then: more platforms**

4. **WhatsApp**, then **Instagram** and **Messenger**, through Meta's official business tools (this needs Meta's business approval first).

**Then: work from Claude**

5. **Kiakia in Claude.** Today an AI assistant on the same computer can already read waiting chats and propose replies. Next, a secure connection with its own sign-in, so the team can ask Claude "who's waiting?" or "draft a reply to Amaka" from anywhere. A person still presses Send.

**Later**

6. **Alerts and a daily summary**, including telling admins straight away when someone requests access.
7. **Per-person stats**, such as each team member's response times.
8. **Voice notes as text.** Customers' voice notes transcribed so they can be read and searched.
9. **Payment links** sent from a chat, with the chat marked once paid.
10. **A phone-friendly version** of the app.

---

## About this demo

- It runs entirely in your browser. There is no server.
- Every customer and message is made up.
- Replies you send stay in your browser tab and disappear when you reload.
- Admin pages, such as Team, are not included.

The source code is private. This repository holds the demo and this overview.
