# PRD Template

Use this template in Stage 3. Fill every section. Don't leave fields blank —
if something truly doesn't apply, say "N/A" and why.

---

## [Feature Name]

**One-liner:** [What this feature does in one sentence. No jargon.]

---

### User Story

As a **[type of user]**,
I want to **[perform this action]**,
so that **[I get this outcome]**.

---

### User Flow

Step-by-step walkthrough of exactly what the user does and sees:

1. User [does X]
2. System [responds with Y]
3. User [does Z]
4. System [confirms / errors / redirects]

Keep it concrete. "User clicks the share button" not "user initiates the sharing flow."

---

### Acceptance Criteria

A feature is done when ALL of these are true:

- [ ] [Criterion 1 — specific, testable, binary]
- [ ] [Criterion 2]
- [ ] [Criterion 3]
- [ ] [Criterion N]

**Good criterion:** "A share link generates a UUID token, not a sequential ID"
**Bad criterion:** "Share links are secure"

---

### Out of Scope

What we are explicitly NOT building in this version:

- [Thing 1] — defer to v2
- [Thing 2] — separate feature
- [Thing 3] — out of product scope entirely

This section is as important as the acceptance criteria. It prevents scope creep
and stops coding agents from over-building.

---

### Open Questions

Things we know we don't know:

| Question | Owner | Needed by |
|---|---|---|
| [Question 1] | [Who decides] | [Before / after shipping] |
| [Question 2] | | |

---

### Stack & Environment

- **Frontend:** [e.g. Next.js 14, React, TypeScript]
- **Backend:** [e.g. FastAPI, Node/Express]
- **Database:** [e.g. Supabase/PostgreSQL, PlanetScale]
- **Auth:** [e.g. Supabase Auth, NextAuth, Clerk]
- **Hosting:** [e.g. Vercel, Railway, Fly.io]
- **Users in:** [e.g. India, EU, US — affects regulations]

---

### Dependencies

Other features or systems this relies on:

- [e.g. "Requires user auth to be implemented first"]
- [e.g. "Depends on file storage bucket being configured"]

---

*Security requirements will be added in Stage 4 and appended below this line.*
