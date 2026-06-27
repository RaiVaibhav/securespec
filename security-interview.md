# Security Interview Reference

Use this in Stage 4. Run through all six dimensions. Map each answer to
specific requirements using the tables below.

---

## The Six Security Dimensions

### 1. Data Sensitivity
**Ask:** What data is being created, stored, or transmitted by this feature?

| Answer | Requirements to add |
|---|---|
| Names, emails, phone numbers | Flag as PII. Encrypt at rest. Don't log raw values. |
| Financial data (amounts, bank details, card info) | Encrypt at rest and in transit. Never expose in URLs. Audit log all access. |
| Government IDs (PAN, Aadhaar, SSN, passport) | Maximum sensitivity. Mask in UI. Never in logs. Strict access control. |
| Health/medical data | Likely HIPAA (US) or equivalent. Consult legal before shipping. |
| File uploads | Validate type, size, content. Scan for malware if other users access them. |
| No sensitive data | Standard practices apply. Move on. |

---

### 2. Trust Boundaries
**Ask:** Who can access this feature's data? Is access controlled?

| Answer | Requirements to add |
|---|---|
| Only the user who created it | Strict ownership check on every request. Use RLS in Supabase. |
| Any logged-in user | Role check needed. Clarify if all roles can access or just some. |
| Users within the same org/team | Tenant isolation. Supabase RLS with org_id filter. |
| Anyone with a link (public) | Use unguessable UUID token. Never sequential IDs. Add expiry. |
| Admin only | Admin role check. Log all admin actions. |
| Anonymous (no login) | Rate limit heavily. Assume adversarial access. |

---

### 3. User Types
**Ask:** Is this a single-user app or multi-tenant? Are there admin roles?

| Answer | Requirements to add |
|---|---|
| Single user only | Simpler — just auth check on every route |
| Multi-tenant (each user has own data) | Row Level Security in database. Never query without user filter. |
| Multi-tenant with teams/orgs | Org-level isolation. user_id AND org_id on every query. |
| Admin roles exist | Privilege escalation risk. Admins should not be able to access data outside their org. Audit admin actions. |
| Public-facing (no login) | Treat all input as adversarial. Rate limit. Validate everything. |

---

### 4. Integrations
**Ask:** Does this feature call any third-party APIs, send webhooks, or use payment providers?

| Answer | Requirements to add |
|---|---|
| Stripe / payment provider | Never log payment details. Use webhook signature verification. Store keys in env vars only. |
| Email provider (SendGrid, Resend etc.) | SPF/DKIM configured. Unsubscribe link in all marketing emails. Rate limit sends. |
| Receiving webhooks | Verify signature on every incoming webhook. Reject unverified. |
| Calling external APIs | Store API keys in env vars. Never in code or client. Rotate if exposed. |
| File storage (S3, Supabase Storage) | Default to private buckets. Generate signed URLs for access. |
| No integrations | Skip this section. |

---

### 5. Geography
**Ask:** Where are your users located?

| Location | Regulations that apply |
|---|---|
| India | **DPDP Act 2023** — Consent for data collection. No data to non-approved countries. WhatsApp preview exposure is a processing event. |
| European Union / UK | **GDPR** — Consent, right to erasure, DPA required if processing EU citizen data. |
| California, USA | **CCPA** — Disclose data sale/sharing. Right to deletion. |
| USA (healthcare) | **HIPAA** — Strict requirements. Consult legal before building. |
| USA (finance) | **GLBA / PCI-DSS** — If handling payment card data, PCI compliance required. |
| Global / unclear | Apply GDPR as baseline — it's the strictest and covers the most cases. |

---

### 6. Sharing Model
**Ask:** Can data from one user be accessed by another user or by someone without an account?

| Answer | Requirements to add |
|---|---|
| No sharing — data stays with creator | Standard auth check on every route. Done. |
| Share with specific named users | Access control list. Track who has access. Allow revocation. |
| Share via link (anyone with link) | UUID token (not sequential ID). Expiry date. Audit log access. Rate limit. Restrict what's visible on shared page to minimum necessary. |
| Public export (CSV, PDF download) | Scope the export to what the user owns. Never export cross-user data. |
| Embeddable / public page | Treat as fully public. No sensitive data on the page. og:image to prevent scraping via social preview. |

---

## Severity Framework

Use these levels when writing requirements:

**🔴 HIGH** — Must be in this implementation. Ship without it and you're exposed.
Examples: auth bypass, SQL injection, unguessable token for public access.

**🟡 MEDIUM** — Strongly recommended. Document explicitly if you're deferring.
Examples: rate limiting, link expiry, restricting visible fields.

**🔵 LOW** — Good practice. Low risk if deferred to v2.
Examples: audit logging, rotating tokens, additional field masking.

---

## Requirement Format

Write each requirement like this:

```
[SEVERITY] [Requirement title]
  Context: Why this matters for this specific feature.
  Implementation: Exactly how to implement it in their stack.
```

Example:

```
🔴 HIGH — Use UUID token for share links, not sequential IDs
  Context: /share/123 lets anyone enumerate other users' invoices by
           incrementing the number. This is OWASP Broken Access Control.
  Implementation: 
    import { randomUUID } from 'crypto'
    const token = randomUUID() // e.g. "a3f9b2c1-4d5e-..."
    Store in share_tokens table with invoice_id FK and created_at.
```

Specific. Stack-aware. Actionable. That's the standard.
