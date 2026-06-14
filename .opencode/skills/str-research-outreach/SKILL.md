---
name: str-research-outreach
description: >-
  Daily short-term rental / vacation rental (STR) market research and personalized B2B
  email outreach for msg2ai.xyz, AI-Ambassador, and ActionNotes (RethinkLedgers). Use
  when asked to research STR news, property managers, hospitality startups, pricing
  trends, platform policy changes (Airbnb, Vrbo, Booking.com), funding rounds,
  partnerships, or industry events; build/maintain an outreach contact database; find
  and verify contact emails (hunter.io); draft or send personalized HTML outreach from
  bart@msg2ai.xyz; or run the "daily STR research and outreach" routine. Covers
  connecting to Zoho Mail (app password / SMTP, OAuth API, or MCP) to send mail.
  Triggers: "STR research", "vacation rental research", "Airbnb research", "short-term
  rental news", "property manager outreach", "STR outreach", "daily STR outreach",
  "draft STR emails".
license: MIT
compatibility: opencode
metadata:
  owner: RethinkLedgers
  brand: msg2ai
  sender: bart@msg2ai.xyz
---

# STR & Vacation Rental Research & Outreach

Daily market research + personalized B2B outreach engine for the msg2ai family of
products, focused on the **short-term rental (STR) and vacation rental** vertical.
This skill mirrors the event-research-outreach workflow but targets property managers,
hosts, STR platforms, proptech startups, and industry events.

Goal each run: produce a dated analysis report of **new** discoveries in the STR
space, grow a deduplicated master contact database, and draft (or send) ~10
personalized, verified outreach emails.

## Inputs / parameters

Ask the user (or accept from the prompt) — sensible defaults in brackets:

- **focus** — `str` (default) | `vacation-rental` | `proptech` | `hospitality`.
- **send_mode** — `draft` (default, safe) | `send`. In `draft` mode, write `.eml`/HTML
  files and DB rows but **do not** send. Only send when the user explicitly says "send".
- **target_count** — emails to prepare this run [10].
- **workdir** — where reports/DB live [`./outreach-str`]. Create if missing.

> Outbound email is outward-facing and hard to reverse. Default to `draft`. Never send
> without an explicit instruction, and never send to an unverified address.

## Workflow

### 1. Daily research — STR & vacation rental analysis
Research and analyze, for the chosen **focus**, items from roughly the last 24–72h:

- **STR market trends & regulation** — city-level policy changes (Dubai DTCM, NYC,
  Barcelona, Paris, Tokyo), licensing requirements, occupancy taxes, host registration.
- **Platform updates** — Airbnb product changes, Vrbo/Expedia strategy, Booking.com
  vacation rentals, Google Travel, new OTAs and niche platforms.
- **Property manager & host news** — large PMs scaling portfolios, M&A in the STR
  management space, professional host networks.
- **Proptech & STR technology** — PMS, dynamic pricing (Beyond, PriceLabs), channel
  managers, guest messaging, smart locks, noise monitoring, AI guest experience.
- **Funding & M&A** — STR tech startups raising rounds, exits, major partnerships.
- **Industry events** — VRWS (Vacation Rental World Summit), STR Share, Airbnb Open,
  Property Management Show, Skift events.
- **Executive moves** — leadership changes at major PM companies, STR platforms, and
  proptech vendors.

Identify and summarize: property managers, hosts, STR platforms, technology vendors,
investors, conference organisers, policy makers, influencers.

Write `./outreach-str/reports/daily-str-analysis-<YYYY-MM-DD>.md`. The report must
contain **only new discoveries / new activity for that day** — do not repeat prior
research unless there is a meaningful update. Cross-check the master DB (step 2) so the
report and the outreach list stay deduplicated.

### 2. Master tracking database (persistent, deduplicated)
Maintain `./outreach-str/outreach-master.csv` (create with the header below on first run).
Before adding anyone, **search the file first**; update the existing row if you find
new info instead of creating a duplicate (dedupe on lowercased `email`, else on
`name|company`).

```
id,name,company,role,email,email_status,linkedin,website,socials,focus,source_url,relevance,status,first_seen,last_touch,draft_path,notes
```

`status` pipeline (one of):
`not_contacted` → `researching` → `draft_created` → `ready_for_review` → `sent` →
`awaiting_response` → `follow_up_needed` → `partnership_active` → `not_a_fit`.

### 3. Contact & opportunity research
For each new qualified target collect: full name, company, role/title, email, LinkedIn,
website, social profiles, portfolio size (if PM), notable articles or talks. Then write a
one-line **relevance** note: how they map to a msg2ai collaboration (guest messaging,
AI concierge for STR properties, automated guest communication, multi-PMS integration,
host community tools). Use `references/msg2ai-positioning.md` for the product framing
and links to cite.

### 4. Verify the email — ask the user
Ask the user which verification service to use before drafting:

1. **Abstract API** — uses `ABSTRACT_API_KEY` from `.env`.
   Check: `curl -s "https://emailreputation.abstractapi.com/v1/?api_key=${ABSTRACT_API_KEY}&email=<email>" | jq '.email_deliverability.status'`
   Accept only `"deliverable"`. Others (`undeliverable`, `unknown`) → skip.
2. **Hunter.io** — uses `HUNTER_API_KEY` from `.env`.
   Run `../event-research-outreach/scripts/hunter_verify.sh "<email>"`. Accept only `deliverable` (treat `risky`/`accept_all` as draft-only).
3. **Smartleads** — uses `SMARTLEADS_API_KEY` from `.env`.
   Call their verification endpoint.
4. **None** — skip verification. Draft all emails but mark status as `unverified`.

Record the result in `email_status`. Draft-only addresses (unverified or failed) can
never be auto-sent.

### 5. Draft the outreach email
One personalized **HTML** email per qualified target:
- From: **Bart Cant** `<bart@msg2ai.xyz>`.
- Personalized to their platform, portfolio, recent initiative, or industry presence
  (no generic copy).
- Reference, where relevant:
  - **AI Ambassador** — AI-driven guest communication and automation for STRs:
    `https://www.ai-ambassador.xyz/events`
  - **ActionNotes** — guest messaging and post-stay follow-up via WhatsApp; no app
    install: `https://www.actionnotes.ai`
  - **msg2ai** — hub for STR AI tools: `https://www.msg2ai.xyz`
- Frame the value: channel-agnostic (works across PMS platforms), WhatsApp-native
  guest experience, automated post-stay CRM integration.
- Warm, concise, professional, partnership-focused. Aim for **target_count** (~10) emails.
- Save each as `./outreach-str/drafts/<YYYY-MM-DD>/<slug>.html` and set `draft_path` +
  `status=draft_created` (or `ready_for_review`).
- Do **not** re-draft for already-contacted targets unless there is a significant new
  development, a follow-up is due, or a new collaboration angle emerged.

### 6. Send (only in send_mode=send, only verified addresses)
Send via Zoho using whichever connection the user configured (see
`../event-research-outreach/references/zoho-setup.md`):
- **OAuth Mail API:** `python3 ../event-research-outreach/scripts/zoho_send.py --to <email> --subject "<s>" --html <file>`
- **SMTP app password:** `python3 ../event-research-outreach/scripts/zoho_smtp_send.py --to <email> --subject "<s>" --html <file>`
- **MCP:** call the Zoho MCP `sendEmail`/`ZohoMail_sendEmail` tool with
  `fromAddress=bart@msg2ai.xyz`, `toAddress`, `subject`, `content` (HTML), `mailFormat=html`.

After a successful send set `status=sent` and `last_touch=<date>`. On failure, leave the
draft and record the error in `notes`.

### 7. Summary
End each run with: # new items researched, # new contacts added, # emails drafted, #
sent (if any), and anything needing human review.

## Connecting to Zoho
Read `../event-research-outreach/references/zoho-setup.md` for full setup of all three
methods (app password + SMTP, OAuth self-client API, and MCP), including how to find
your Zoho data-center (.com vs .eu) and the required scopes.

## Shared infrastructure
This skill shares scripts and references with the sibling skills
(`event-research-outreach`, `hotel-research-outreach`):
- `../event-research-outreach/scripts/zoho_send.py` — send via Zoho OAuth API.
- `../event-research-outreach/scripts/zoho_smtp_send.py` — send via Zoho SMTP.
- `../event-research-outreach/scripts/hunter_verify.sh` — verify email addresses.
- `../event-research-outreach/references/zoho-setup.md` — Zoho connection guide.
- `../event-research-outreach/references/msg2ai-positioning.md` — product positioning.

## Conventions & guardrails
- Idempotent: re-running the same day should not duplicate report entries, DB rows, or emails.
- Never hardcode secrets in reports/drafts. Read tokens from env (see references).
- Respect opt-outs and anti-spam norms: one tailored email, clear value, easy to ignore;
  honor any prior "not_a_fit"/unsubscribe in the DB.
- Keep all generated artifacts under `workdir` for local review. **Do NOT commit them** —
  `outreach-master.csv` and the drafts contain third-party personal data (names, emails,
  LinkedIn). On first run, write a `.gitignore` containing `*` into `workdir` so the contact
  DB and drafts can never be accidentally committed (GDPR/privacy). Version-control the
  skill itself, not the people you researched.
