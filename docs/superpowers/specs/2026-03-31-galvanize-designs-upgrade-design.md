# Galvanize-Designs Portfolio Upgrade — Design Spec

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Upgrade galvanizedesigns (GitHub Pages portfolio) with a deep Recon AI case study page and honest WIP project cards — targeting a technical audience (CTOs, senior engineers, GovCon decision-makers).

**Architecture:** Single-page portfolio (index.html) links out to a standalone case study page (recon-ai.html). All pages share the same dark navy design system. No frameworks — vanilla HTML/CSS matching existing codebase.

**Design System:** Dark navy (`#060d1a`), orange accent (`#f97316`), slate text, Inter-style system fonts. Match existing index.html exactly — same CSS variables, same card patterns, same button styles.

---

## Section 1: index.html Changes

### Recon AI Featured Section
- Add metrics bar below the existing headline:
  - `$18,000/yr → $15/mo` · `Live Beta` · `Built in 6 sprints`
- Add "Read Full Case Study →" button (btn-primary style) linking to `recon-ai.html`
- Keep existing mockup UI and live app button

### Journal Digitization Card
- Add "Work in Progress" badge (amber `#f59e0b`, pill style, top-right of card)
- Update description:
  > Automated n8n workflow that ingests handwritten journal photos from Google Drive, extracts text via Gemini Vision AI, and archives entries to Notion + GitHub with a living portfolio slideshow. Currently ~40% complete — Gemini integration built, Notion sync in progress.
- No CTA button — replace with disabled "In Progress" indicator

### Proposal AI Card
- Add "Work in Progress" badge (same amber style)
- Update description:
  > Standalone tool for government contractors to paste a Statement of Work, select their certifications, and receive a full 5-section technical proposal in under 60 seconds. SAM.gov + Claude pipeline. Planned Q2 2026.
- No CTA button — replace with disabled "Coming Soon" indicator

---

## Section 2: recon-ai.html — Deep Case Study Page

### Navigation
- Same fixed nav as index.html
- Logo links back to index.html
- Nav links: `← Back to Portfolio` | `View Live App`

### Hero Section
- Project name: **GovOpps AI Recon**
- Tagline: *Federal contract intelligence — built to replace $18,000/year enterprise software*
- Stack badges: `Next.js` · `Supabase` · `Claude AI` · `SAM.gov API` · `Cloudflare Pages`
- Two CTAs: `View Live App →` (govopps-ai-recon.pages.dev) · `← Back to Portfolio`

### Section 1: The Problem
- What GovCon contractors paid before: $1,500/month for tools like GovWin IQ, Deltek
- What was broken: bloated interfaces, no AI scoring, no proposal assistance, priced out small businesses
- The opportunity: SAM.gov is public. Claude can score and summarize. Build the $15/mo alternative.

### Section 2: Architecture
Text-based system diagram showing data flow:
```
SAM.gov API → Opportunity Ingestion
     ↓
Next.js App Router (Cloudflare Pages)
     ↓
Supabase (PostgreSQL + Auth + RLS)
     ↓
Claude AI (Anthropic) — Scoring + Summarization
     ↓
User Dashboard — Filtered, Scored, Actionable
```
- Brief explanation of each layer's role
- Why each technology was chosen (Next.js static export for Cloudflare, Supabase for auth + RLS security, Claude for AI scoring)

### Section 3: Build Process
Six sprints, each with:
- Sprint name/goal
- Key decision made
- Problem encountered + how it was solved

Sprint breakdown:
1. **Sprint 1 — Foundation:** Next.js scaffold, Supabase schema, SAM.gov API integration
2. **Sprint 2 — Opportunity Pipeline:** Ingestion, deduplication, storage
3. **Sprint 3 — AI Scoring:** Claude integration, scoring rubric, prompt engineering
4. **Sprint 4 — User Auth + Dashboard:** Supabase Auth, RLS policies, filtered views
5. **Sprint 5 — Security Hardening:** IDOR vulnerability discovery and fix, user data isolation
6. **Sprint 6 — Beta Launch:** Cloudflare Pages deploy, beta user onboarding (Zach — Hodge Group Investments)

### Section 4: Results
| Metric | Before | After |
|--------|--------|-------|
| Monthly cost | $1,500/mo (GovWin IQ) | $15/mo |
| Annual savings | — | $17,820/yr |
| Time to find relevant opportunities | 2-3 hours manual | < 5 minutes |
| Proposal generation | Manual, 4-8 hours | 60 seconds (planned) |

- Beta user: Zach, Hodge Group Investments & Contracting LLC
- Status: Live, gathering feedback on SAM.gov refresh and AI scoring accuracy

### Section 5: What's Next
- Fix remaining security vulnerabilities before second beta user
- Proposal generation feature (Sprint 7)
- Pricing page + paid tier
- Open beta Q2 2026

### Footer
Same footer pattern as index.html — links back to portfolio, email, GitHub.

---

## Design Constraints

- **No new dependencies** — vanilla HTML/CSS only, matches existing codebase
- **Same CSS variables** — copy `:root` block from index.html exactly
- **Same component patterns** — cards, buttons, sections, nav all match index.html
- **Mobile responsive** — match existing breakpoints from index.html
- **Sharp and modern** — use existing design system; no visual inconsistency between pages

---

## Files

| File | Action | Description |
|------|--------|-------------|
| `index.html` | Modify | Add metrics bar, case study button, WIP badges, updated project descriptions |
| `recon-ai.html` | Create | Full deep case study page |
| `docs/superpowers/specs/2026-03-31-galvanize-designs-upgrade-design.md` | Create | This spec |

---

## Out of Scope

- Style guide (flagged — to be done as a separate future task)
- Contact page (separate future task)
- Services page (separate future task)
- galvanizedesigns.com domain upgrade (separate project — Cloudflare Pages, different codebase)
