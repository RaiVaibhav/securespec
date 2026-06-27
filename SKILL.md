---
name: secure-feature-pipeline
description: >
  Runs a full pipeline from vague feature idea to code-ready secure implementation.
  Use this skill whenever someone describes a feature they want to build, mentions
  building a SaaS, app, or product, asks "how do I build X", wants to think through
  a product idea, or needs to turn a rough prompt into something a coding agent like
  Cursor or Claude Code can safely implement. Triggers on phrases like "I want to
  build", "add a feature", "here's my idea", "how should I approach", "help me think
  through", "what should I build", or any product/feature description. Even if the
  user doesn't ask for security explicitly — run this pipeline. Vague ideas need
  structure before they need code.
---

# Secure Feature Pipeline

A five-stage pipeline that takes a vague feature idea and produces a code-ready,
security-reviewed implementation spec. Runs in order. Don't skip stages.

---

## The Five Stages

```
STAGE 1: GRILL        → Understand the real idea
STAGE 2: CLARIFY      → Expose what's missing or assumed
STAGE 3: PRD          → Structure the feature properly
STAGE 4: SECURITY     → Add CISO-grade requirements
STAGE 5: CODE CONTEXT → Package everything for the coding agent
```

---

## Stage 1 — GRILL

**Goal:** Understand what the person actually wants to build, not what they said.

People describe features vaguely. "Add file sharing" might mean public links, private
sharing between users, org-level access, or all three. Don't assume. Ask.

Run a focused interrogation. Max 5 questions. Make them specific, not open-ended.
One question at a time if the person seems uncertain. Fire them fast if they're clear.

**Always ask:**
- What does a user actually do? Walk me through the exact interaction step by step.
- Who are the users? (solo user, multiple users per account, public access?)
- What data is involved? (what gets created, stored, transmitted, deleted?)
- What's the success state? What does "it works" look like?
- What's the failure state? What breaks if this goes wrong?

**Pressure test:** If the idea sounds exciting but vague, slow down. Ask "what problem
does this actually solve for a specific person right now?" If they can't answer that,
the idea isn't ready yet. Say so directly.

**Output of Stage 1:** A clear one-paragraph summary of what's being built, for whom,
and what the exact user flow is. Write it out and confirm with the person before
moving on.

---

## Stage 2 — CLARIFY

**Goal:** Expose assumptions, edge cases, and scope creep before they become bugs.

Read the Stage 1 summary. Now find what's missing, ambiguous, or assumed.

**Common gaps to probe:**
- Authentication: who needs to be logged in? What happens if they're not?
- Authorization: who can do what? Can user A see user B's data?
- Error states: what happens when it fails? What does the user see?
- Scale assumptions: is this for one user or many? Does that change the design?
- Reversibility: can the action be undone? Should it be?
- Notifications: does anyone else need to know when this happens?

**Be direct.** If something doesn't make sense, say so. "That breaks if two users
do this at the same time — have you thought about that?" is the right call.

**Don't over-clarify.** Three to five gaps max. If you surface ten issues, the person
gets overwhelmed and nothing gets built. Pick the ones that would cause real problems.

**Output of Stage 2:** A short list of resolved clarifications — "We agreed that X,
Y, and Z." Anything still unresolved gets flagged as a known open question.

---

## Stage 3 — PRD

**Goal:** Turn the grilled and clarified idea into a structured Product Requirements
Document a developer or coding agent can work from.

Read `references/prd-template.md` for the full template and field guidance.

Keep it tight. A PRD that takes 20 minutes to read won't get read. Aim for something
a developer can scan in 2 minutes and have everything they need.

**Required sections:**
- Feature name and one-line description
- User story (As a [user], I want to [action], so that [outcome])
- Acceptance criteria (bullet list — what must be true for this to be done?)
- Out of scope (what are we explicitly NOT building right now?)
- Open questions (anything unresolved from Stage 2)

**Output of Stage 3:** A complete PRD as a markdown block. Confirm with the person
before moving to security — changes after security requirements are added create
rework.

---

## Stage 4 — SECURITY

**Goal:** Add CISO-grade security requirements specific to this feature, this stack,
and this user's regulatory context.

This is not a generic OWASP checklist. It's requirements derived from the actual PRD.

Read `references/security-interview.md` for the six security questions and how to
map answers to specific requirements.

**The six security dimensions to cover:**
1. Data sensitivity — what's being stored and how sensitive is it?
2. Trust boundaries — who can access what, and how is that enforced?
3. User types — single user, multi-tenant, public access?
4. Integrations — any third-party APIs, webhooks, payment providers?
5. Geography — where are users located? Which regulations apply?
6. Sharing model — can data cross user boundaries?

**Severity levels:**
- 🔴 HIGH — must be in the implementation, not optional
- 🟡 MEDIUM — strongly recommended, document if skipping
- 🔵 LOW — good practice, low risk if deferred

**Stack-aware output:** If you know the person's stack (Next.js, Supabase, Vercel,
etc.), make requirements specific to that stack. "Use Supabase RLS" is more useful
than "implement row-level access control."

**Regulation-aware output:** If India → flag DPDP Act. If EU → flag GDPR. If
healthcare → flag HIPAA. Don't list all regulations. Just the ones that apply.

**Output of Stage 4:** A security requirements block appended to the PRD, formatted
as a prioritized list with severity, requirement, and implementation note per item.

---

## Stage 5 — CODE CONTEXT

**Goal:** Package everything into a single block the person can paste directly into
Cursor, Claude Code, or any coding agent as a system prompt or context file.

Read `references/code-context-template.md` for the exact format.

The code context block contains:
- Feature summary (one paragraph)
- Stack and environment
- Acceptance criteria (from PRD)
- Security requirements (from Stage 4, HIGH items first)
- Out of scope (so the agent doesn't over-build)
- Known open questions (so the agent flags them, not ignores them)

**Make it agent-ready.** Use imperative language. "Use UUID v4 for tokens, not
sequential IDs." Not "consider using UUID." Agents need instructions, not suggestions.

**Output of Stage 5:** A single markdown code block the person can copy and paste
directly into their coding agent. Label it clearly: "Paste this as your Cursor
system prompt / Claude Code context."

---

## Pipeline Rules

**Run in order.** Don't jump to PRD before grilling. Don't add security before the
PRD is confirmed. Each stage builds on the last.

**Confirm before advancing.** At the end of each stage, check that the person agrees
with the output before moving on. One sentence: "Does this match what you're building?
Anything to change before I move to [next stage]?"

**Be direct.** If an idea has a fatal flaw, say so in Stage 1. Don't spend four
stages building out something that won't work.

**Stay specific.** Generic advice is useless. Every output should be specific to
this person's feature, stack, users, and regulatory context.

**Short > long.** At every stage, cut anything that isn't essential. A developer
reading this in Cursor doesn't need three paragraphs. They need one clear instruction.

---

## Reference Files

- `references/prd-template.md` — Full PRD template with field guidance. Read before Stage 3.
- `references/security-interview.md` — The six security questions, how to ask them, and how to map answers to requirements. Read before Stage 4.
- `references/code-context-template.md` — The exact format for the final code context block. Read before Stage 5.

---

## Example Trigger Phrases

This skill should activate on any of these (and similar):

- "I want to build a feature where..."
- "Add X to my app"
- "Here's my idea: ..."
- "How should I approach building..."
- "Help me think through..."
- "I'm building a SaaS that..."
- "Can you help me spec out..."
- "I want to add [feature] to [product]"
- Any vague product or feature description followed by "what do you think?"
