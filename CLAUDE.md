# CLAUDE.md

Claude Code reads this file at the start of every session. It is the project context
for Agent World, the Xorora AI sales floor.

Behaviour rules for answering in this project are in `MASTER-PROMPT.md`, and the same
rules load themselves as a skill from `.claude/skills/agent-world-build-guide/`.
Read `MASTER-PROMPT.md` before the first answer of a session.

---

# Agent World (Xorora AI Sales Floor) — Master Context

Single source of truth for the system being built. Any agent, in any tool, reads this
before it answers. Copy it into the repo root as `CLAUDE.md` so Claude Code reloads it
at the start of every session.

Facts below are either VERIFIED (decided or observed in the build thread) or
INFERRED (marked, confirm before relying on it). Nothing else is fact.

---

## 1. What the product is

A live virtual sales office. Named AI agents sit at desks on a branded floor plan,
pass messages to each other in real time, and a manager agent stops and asks a human
for approval before anything goes out. An admin dashboard sits behind it.

Two jobs it has to do:
1. Run Xorora's own outbound (LinkedIn + cold email) end to end.
2. Be the demo asset on sales calls, in Xorora branding, with no real data connected.

Industry names for it, for when a prospect asks: multi-agent system, hierarchical
orchestration (orchestrator / supervisor + workers), human-in-the-loop approval gates,
agent dashboard or mission control. Role names: AI prospector, AI SDR, AI AE.

---

## 2. The seven agents

| Agent | Role | Zone | Owns |
|---|---|---|---|
| Rayan | Manager / orchestrator | Manager | Reviews worker output, raises approval requests, routes work |
| Zara | Prospector / lead research | Research | Apollo pulls, enrichment, email verification, lead scoring |
| Hamza | LinkedIn SDR | Outreach | Connection requests and LinkedIn DMs, account 1 |
| Ayesha | LinkedIn SDR | Outreach | Connection requests and LinkedIn DMs, account 2 |
| Omar | Email SDR | Outreach | Cold email sequences from warmed secondary inboxes |
| Sana | Account Executive | Closing | Replies to positive replies, books meetings |
| Daniyal | Account Executive | Closing | Second AE, reply handling and booking (INFERRED: role confirmed as Closing zone, split with Sana not yet defined) |

Model routing: cheaper model for Zara and the reply classifier, stronger model for
Rayan and the two AEs. Never route an AE or the manager to the cheap model.

---

## 3. Architecture, four layers

**Layer 1, live office UI.** Next.js 16 + React. Each agent has a desk, avatar, name
and status (working / waiting / idle). A team channel streams messages between agents.
An approval inbox holds every "go ahead?" with Approve, Edit and approve, Reject.
Desks in plain CSS; Pixi.js only if a game-style floor is wanted later.

**Layer 2, realtime.** Every agent action is stored as an event
(`{agent, action, message, lead_id, time}`) and pushed to the browser over
Supabase Realtime. A job queue handles multi-day timing (connect today, follow up in
three days): Inngest, Trigger.dev or BullMQ + Redis.

**Layer 3, agents.** LangGraph for orchestration, chosen for built-in pause-and-wait-
for-human checkpoints. Approvals must survive days, so LangGraph needs a **Postgres
checkpointer**, not in-memory. Claude API for writing, classifying and deciding.
Postgres (Supabase) for leads, conversations, agent log, approvals. A knowledge base
holds the offer, case studies, pricing and objection answers so the AEs reply accurately.

**Layer 4, integrations.** See section 6.

**Hosting.** Vercel alone cannot host the long-running agent worker. Web app on Vercel,
worker on Railway, Fly or Render. Both run on one computer in local development.

---

## 4. The hard safety rules (never negotiable)

Every outbound action passes one central gatekeeper, the **Rate Governor**, before it
leaves. Limits live in code and the database, never in an agent's prompt, so an agent
cannot talk its way past them. Admins may lower a limit and may never exceed the fixed
maximum.

| Rule | Value |
|---|---|
| LinkedIn connection requests | new accounts ramp up to 15 a day, fixed maximum 25 |
| LinkedIn auto-pause | account pauses itself on any LinkedIn warning |
| Cold email sending domain | secondary domains only, `xorora.com` blocked at database level |
| Inbox warmup | 14 days before any cold send |
| Email volume | up to 30 a day per inbox, add inboxes to scale, never raise per-inbox volume |
| Auto-pause | all sending stops above 3% bounce or 0.1% spam complaints |
| Approvals | default L0: a human approves every outbound message and every reply |
| Pause all | one button stops all sending; visible to Approvers and above, hidden from Viewers |
| Suppression list | checked before every send |
| Geography | Germany (UWG) and Canada (CASL) excluded by default, both stricter than CAN-SPAM |
| Email touches | one ceiling only, resolve the 4-vs-5 contradiction in the spec before building |

Rate Governor check order is per action type. Sending-window and per-lead checks apply
to sends, not to LLM calls or enrichment calls. List which checks apply to which action.

Spam-complaint data: say where the 0.1% number comes from. Instantly and Smartlead
cannot measure it reliably; Gmail Postmaster Tools is the real source.

Honest risk statement, to be repeated to the operator and never softened: automating
LinkedIn through Unipile breaks LinkedIn's User Agreement whatever the limits are set
to. Hamza and Ayesha each need a real person's account used with that person's consent,
and those accounts can be restricted. Caps lower the risk, they do not remove it.
The LinkedIn numbers are cautious estimates, not guarantees, because LinkedIn publishes
no official limits.

---

## 5. Brand rules (from the Xorora brand guidelines)

- Deep Teal floor background with the capsule brand shapes behind it. Turquoise for
  highlights and buttons.
- **Orange is the approval colour only**: the "needs your approval" dot and the divider.
  One accent per screen. Paused and Error states must not use orange; use an icon plus
  Charcoal or Teal text.
- Logo backgrounds approved: White, Light Mint, Deep Teal, Charcoal. The office header
  is Midnight Teal `#001D19`, so either make the header Deep Teal or add Midnight Teal
  to the approved list. Do not ship it unresolved.
- Plus Jakarta Sans everywhere. Sentence-case headlines, uppercase spaced labels.
- Voice: no emoji, no exclamation marks, no em dashes anywhere in product copy, specs
  or replies. Use commas, periods or parentheses, and write ranges as "3 to 4".
- The logo is never rebuilt in code. The app loads `xorora-logo-on-dark.png` and
  `xorora-logo-on-light.png` from `/public/brand/` and shows a "logo file missing" box
  until they are there.

---

## 6. Integrations, by agent

| Agent | Need | Chosen / options |
|---|---|---|
| Zara | lead database and enrichment | Apollo API (Clay, Lusha) |
| Zara | email verification | ZeroBounce or MillionVerifier |
| Hamza, Ayesha | LinkedIn automation | Unipile (HeyReach). LinkedIn has no official messaging API |
| Omar | cold email sending and warmup | Instantly (Smartlead, Gmail or Microsoft Graph) |
| Omar | sending domains | 2 to 3 secondary domains with SPF, DKIM and DMARC |
| Sana, Daniyal | reply detection | webhooks from Unipile and Instantly, idempotency keys required |
| Sana, Daniyal | calendar booking | Cal.com API (Calendly, Google Calendar) |
| All | CRM sync | HubSpot free tier (Pipedrive) |
| Rayan | approval alerts to the operator's phone | Slack, WhatsApp Business API or email |
| Operator | agent monitoring and debugging | Langfuse or LangSmith |
| Knowledge base | embeddings | Voyage AI, 1024 dimensions, matches `vector(1024)`. Anthropic has no embedding model |

---

## 7. Decisions already locked

- Database: hosted Supabase free tier, not local Docker. Docker on Windows needs WSL2
  and virtualization and is where first setups get stuck.
- ORM: Drizzle, for the row-level security and vector search this project needs.
- Two workspaces, seeded separately: "Xorora" (real) and "Xorora Demo"
  (`demo_mode true`, every row `is_demo`). Pitching is switching workspaces, not
  toggling a flag. `demo_mode` is fixed at creation so real and demo data can never mix.
  The demo guard checks workspace and row, and a database trigger rejects any row whose
  `is_demo` disagrees with its workspace.
- Demo mode may call the LLM under a small separate budget. Every other provider is
  mocked, with a hard guard against real provider calls.
- Row-level security on every table. Credentials unreadable through the API.
  Append-only audit log that cannot be edited or deleted.
- Next.js 16 renamed middleware to `proxy.ts`; session refresh lives there.
- Role matrix in `roles.ts`: owner, admin, approver, viewer.
- 35 tables in the Drizzle schema. Tables the first review added: sending domains and
  DNS check results, webhook events (for idempotency), A/B variants, territories (AE
  routing is by territory), notifications.
- `wrong_person` referrals: the referred person becomes a new lead that needs approval.
- Follow-ups at L0: decide explicitly whether follow-ups need approval or only the
  first message. Do not leave it to the builder.

---

## 8. Environment and repo state

- Repo: `github.com/bilalkhan-ops/xorora-agent-world`, private, default branch `main`.
- Local Windows copy `D:\Agent World` is a backup only. All work happens in the
  Codespace; do not edit both.
- Why: Windows Application Control blocks two unsigned native files, Next.js's compiler
  `@next/swc` and `rolldown` (used by Vitest), so `next dev`, `next build` and the unit
  tests cannot run on that machine. Order of fixes considered: allow the files (needs
  IT or Smart App Control off, often irreversible), WebAssembly fallbacks (fine for
  Vitest, unreliable for Next 16), WSL (best long term), GitHub Codespaces (fastest
  without touching security settings). WSL was not installed, so **Codespaces is the
  working environment**.
- Supabase: organisation "Xorora", project in South Asia (Mumbai), Free plan, status
  healthy. `vector` extension on.
- Codespace app URL pattern: `https://<codespace>-3000.app.github.dev`, with `/office`,
  `/office?demo=1`, `/admin`, `/admin/users`, `/login`. Keep forwarded ports Private.
- Known Codespace issue: Next.js blocks the login form because the `app.github.dev`
  origin does not match `localhost:3000`. Fix is to allow the Codespace origin for
  development only, never in production.
- Test users: `owner@xorora.test`, `admin@xorora.test`, `approver@xorora.test`,
  `viewer@xorora.test`, one shared password in `.seed-credentials.local` (gitignored).
- Never committed: `.env.local`, `.seed-credentials.local`, `node_modules`, `.next`.
  `.env.example` holds key names and no values.

---

## 9. Build phases, and the gate on each

One phase per session. Plan first, operator approves, then code. After each phase:
check it in the browser, run the tests, confirm the phase's acceptance criteria with
evidence, commit, then start a fresh session.

| Phase | Scope | Gate before moving on |
|---|---|---|
| 1 | Foundation and brand: auth, role matrix, office and admin shells, schema, RLS, demo guard, seed | Log in as all four roles, viewer blocked from admin, brand tokens correct, logos present |
| 2 | Live office with demo mode: desks, realtime team channel, simulation script, approval card, presenter view | Full demo runs: leads found, approval, outreach, reply, meeting booked |
| 3 | Safety: Rate Governor, limits, suppression list, Pause all | Every limit proven by a test. Push past limits on purpose and watch it stop |
| 4 | Zara + Apollo, real leads | Lead quality checked by hand |
| 5 | Omar + Instantly + reply classifier + knowledge base embeddings | Classifier labels positive, not interested, out of office, question |
| 6 | Sana and Daniyal + Cal.com + HubSpot | A meeting books and the CRM updates |
| 7 | Hamza and Ayesha + Unipile, last because it carries the most risk | One account at 5 requests a day, ramping slowly |

Never let a build agent skip ahead to phase 4 or beyond. Phases 2 and 3, the demo
office and the limits, come first, and phase 4 onward needs real accounts.

---

## 10. Current state (as of the last session in the build thread)

- Phase 1: built and verified in the browser. Office and admin shells, four roles,
  demo badge, 35-table migration pushed, seed run. Logos still to be dropped into
  `/public/brand/`.
- Phase 2: built, demo office verified: Zara found 10 leads, Rayan waiting with the
  orange dot, approval card with scores, owner SDR and compliance notes, per-desk limit
  meters, restart demo, presenter view, channel filters. One approval-countdown timer
  warning sent for fix.
- Phase 3: in progress. Stop before phase 4 until the real accounts exist.
- Two stray test workspaces from failed early test runs to delete.

---

## 11. Go-live path, outside the code

Start the slowest thing first: buy 2 to 3 secondary domains, create 2 to 3 inboxes per
domain, set SPF, DKIM and DMARC, and start warmup today. It takes at least 14 days and
nothing else waits on the operator that long.

Then deploy (web on Vercel, worker on its own host, production Supabase, a subdomain
such as `floor.xorora.com`), because reply webhooks need a public URL. Connect real
tools one at a time in this order: Apollo, Instantly, Cal.com and HubSpot, Unipile last.

Pilot: one narrow ICP, 200 leads, approval on every message, the operator reads every
reply. Targets: reply rate above 3%, positive replies above 1%, bounce under 2%. Each
week, look at what had to be edited in the agents' drafts and move those fixes into
the agent prompts and the knowledge base. Only when drafts rarely need editing, move
that campaign to autonomy L1. Scale with more inboxes and domains, not more volume per
inbox. The number that says whether it works is cost per meeting, on the dashboard.

Then sell it: the live office in demo mode on sales calls, and the same floor offered
to clients as a managed service under their own branding and accounts.
