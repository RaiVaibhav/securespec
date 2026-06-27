# secure-feature-pipeline

A Claude skill that takes a vague feature idea and produces a code-ready, security-reviewed implementation spec. No more shipping broken access control because you forgot to think it through.

---

## The Problem

You open Cursor and type:

> *"add a feature where users can share invoice links with their clients without logging in"*

Cursor builds it. You ship it. Three weeks later you find out anyone could enumerate every invoice in your database by changing the number in the URL.

Not because you're careless. Because nobody asked the right questions before the code was written.

This skill asks them.

---

## What It Does

Five stages. Runs in order. Don't skip any.

```
STAGE 1: GRILL        → What are you actually building?
STAGE 2: CLARIFY      → What's missing, ambiguous, or assumed?
STAGE 3: PRD          → Structure it properly
STAGE 4: SECURITY     → Add CISO-grade requirements
STAGE 5: CODE CONTEXT → Package it for your coding agent
```

You go in with a one-sentence idea. You come out with a single block you paste into Cursor or Claude Code — with security requirements already in the prompt.

---

## How to Use It

### In Kiro / Claude with Skills

Drop the `secure-feature-pipeline` folder into your skills directory. Then just describe what you want to build:

> "I want to add file uploads to my SaaS"

> "Build me a team invite system"

> "Add a public profile page for each user"

The skill triggers automatically and runs the full pipeline.

### Manually (any LLM)

Paste the contents of `SKILL.md` as a system prompt. Then describe your feature. The pipeline runs from there.

---

## What You Get at the End

A single markdown block — ready to paste into Cursor, Claude Code, or any coding agent as context. It contains:

- What you're building (one clear paragraph)
- Your stack
- Acceptance criteria (binary, testable)
- Security requirements (HIGH / MEDIUM / LOW, stack-specific)
- Out of scope (prevents the agent from over-building)
- Open questions (the agent flags these instead of guessing)

---

## The Security Layer

Stage 4 covers six dimensions for every feature:

| Dimension | What it catches |
|---|---|
| Data sensitivity | PII, financial data, government IDs — are they stored safely? |
| Trust boundaries | Who can access what? Is that enforced in the database? |
| User types | Multi-tenant isolation, admin privilege escalation |
| Integrations | Webhook signature verification, API key storage |
| Geography | GDPR, India's DPDP Act, CCPA, HIPAA — which applies to you? |
| Sharing model | Public links, exports, embeds — can data cross user boundaries? |

Requirements come out stack-specific. If you're on Supabase, it tells you to use RLS. If you're on Vercel, it tells you to use Edge middleware for rate limiting. Not generic OWASP advice. Actual implementation instructions.

---

## Real Example

**Input:**
> "add a feature where my users can share invoice links with their clients without logging in"

**What the skill catches before you build:**

- 🔴 Sequential IDs in the URL let anyone enumerate other users' invoices
- 🔴 Links never expire — invoice data from 2 years ago stays public forever
- 🟡 WhatsApp fetches the URL for preview cards — exposes invoice data to WhatsApp servers (DPDP Act issue for India)
- 🟡 No rate limiting — database can be scraped in under an hour
- 🔵 No audit log for who accessed the link

**What goes into Cursor:**

A complete context block with the UUID token implementation, 30-day expiry code, og:image fix for WhatsApp, Vercel Edge middleware config for rate limiting, and Supabase RLS policy — all written out, ready to use.

---

## Folder Structure

```
secure-feature-pipeline/
├── README.md                         ← you're here
├── SKILL.md                          ← the skill — all 5 stages
└── references/
    ├── prd-template.md               ← Stage 3 PRD template
    ├── security-interview.md         ← Stage 4 — the 6 questions + requirement lookup tables
    └── code-context-template.md      ← Stage 5 — output format + filled example
```

---

## Who This Is For

Solo builders, indie hackers, small teams. People who are shipping real products without a dedicated security engineer. People who use Cursor or Claude Code to build fast and want to build safely at the same speed.

It's not for enterprises with existing security teams and compliance programs. They have Clover and Apiiro for that. This is for everyone else.

---

## Inspired By

- [Matt Pocock's `grill-me` skill](https://github.com/mattpocock/skills) — the structured interrogation pattern that Stage 1 and 2 are built on
- [MatterSec](https://mattersec.com) — agent supervision during coding sessions (the complementary layer to what this skill does)

---

*Built June 2026*
