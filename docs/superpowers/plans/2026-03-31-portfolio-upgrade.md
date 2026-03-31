# Portfolio Upgrade Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a deep Recon AI case study page (`recon-ai.html`) and update project cards on `index.html` with WIP badges and honest descriptions.

**Architecture:** Two-file vanilla HTML/CSS project. `index.html` gets a case study link button and updated WIP card content. `recon-ai.html` is a new standalone page using the exact same CSS variables, nav, and component patterns as `index.html`. No frameworks, no build step, no dependencies.

**Tech Stack:** Vanilla HTML5, CSS3 (inline `<style>` block matching index.html pattern), GitHub Pages static hosting.

---

## File Map

| File | Action |
|------|--------|
| `index.html` | Modify — add "Read Full Case Study →" button to Recon AI section; update Journal Digitization and AI Proposal Writer cards |
| `recon-ai.html` | Create — full standalone case study page |

---

## Task 1: Update index.html — Recon AI Case Study Button

**Files:**
- Modify: `index.html` (lines ~872–875, the `.featured-links` div)

- [ ] **Step 1: Open index.html and locate the featured-links div**

Find this exact block (around line 872):

```html
          <div class="featured-links">
            <a href="https://govopps-ai-recon.pages.dev" class="btn-primary" target="_blank" rel="noopener">View Live App &rarr;</a>
            <a href="https://github.com/GradyHodge/recon-ai/raw/main/docs/TUTORIAL.html" class="btn-secondary" target="_blank" rel="noopener">&#128229; Download Tutorial</a>
          </div>
```

- [ ] **Step 2: Replace the featured-links div with the updated version**

```html
          <div class="featured-links">
            <a href="https://govopps-ai-recon.pages.dev" class="btn-primary" target="_blank" rel="noopener">View Live App &rarr;</a>
            <a href="recon-ai.html" class="btn-secondary">Read Full Case Study &rarr;</a>
          </div>
```

Note: Removed the Tutorial download link (replaced with case study). The tutorial link can be added inside the case study page instead.

- [ ] **Step 3: Verify in browser**

Open `index.html` in a browser (double-click or `open index.html`).

Expected: Two buttons under Recon AI — "View Live App →" (orange) and "Read Full Case Study →" (outline). The second button should be a dead link for now (recon-ai.html doesn't exist yet — that's fine at this step).

- [ ] **Step 4: Commit**

```bash
cd /Users/bossmonkey/projects/Galvanize-Designs
git add index.html
git commit -m "feat: add case study link to Recon AI featured section"
```

---

## Task 2: Update index.html — WIP Project Cards

**Files:**
- Modify: `index.html` (lines ~944–981, the `.projects-grid` section)

- [ ] **Step 1: Locate the Journal Digitization card**

Find this block (around line 944):

```html
      <div class="project-card">
        <div class="project-icon green">&#128196;</div>
        <h3 class="project-card-title">Journal Digitization Pipeline</h3>
        <p class="project-card-desc">Automated n8n workflow that ingests handwritten journal photos from Google Drive, extracts text via Gemini Vision AI, and archives entries to Notion + GitHub with a living portfolio slideshow.</p>
        <div class="project-card-tags">
          <span class="project-card-tag">n8n</span>
          <span class="project-card-tag">Gemini AI</span>
          <span class="project-card-tag">Google Drive</span>
          <span class="project-card-tag">Notion API</span>
        </div>
        <span class="project-card-status status-building">In Progress</span>
      </div>
```

- [ ] **Step 2: Replace Journal Digitization card with updated content**

```html
      <div class="project-card">
        <div class="project-icon green">&#128196;</div>
        <h3 class="project-card-title">Journal Digitization Pipeline</h3>
        <p class="project-card-desc">Automated n8n workflow that ingests handwritten journal photos from Google Drive, extracts text via Gemini Vision AI, and archives entries to Notion + GitHub with a living portfolio slideshow. Currently ~40% complete — Gemini Vision integration built, Notion sync in progress.</p>
        <div class="project-card-tags">
          <span class="project-card-tag">n8n</span>
          <span class="project-card-tag">Gemini Vision AI</span>
          <span class="project-card-tag">Google Drive</span>
          <span class="project-card-tag">Notion API</span>
        </div>
        <span class="project-card-status status-building">Work in Progress</span>
      </div>
```

- [ ] **Step 3: Locate the AI Proposal Writer card**

Find this block (around line 970):

```html
      <div class="project-card">
        <div class="project-icon blue">&#128640;</div>
        <h3 class="project-card-title">AI Proposal Writer (Next)</h3>
        <p class="project-card-desc">Standalone tool for government contractors to paste an SOW, select their certifications, and receive a full 5-section technical proposal in under 60 seconds. SAM.gov + Claude pipeline.</p>
        <div class="project-card-tags">
          <span class="project-card-tag">Next.js</span>
          <span class="project-card-tag">Claude AI</span>
          <span class="project-card-tag">SAM.gov</span>
          <span class="project-card-tag">Stripe</span>
        </div>
        <span class="project-card-status status-planned">Planned</span>
      </div>
```

- [ ] **Step 4: Replace AI Proposal Writer card with updated content**

```html
      <div class="project-card">
        <div class="project-icon blue">&#128640;</div>
        <h3 class="project-card-title">AI Proposal Writer</h3>
        <p class="project-card-desc">Standalone tool for government contractors to paste a Statement of Work, select their certifications, and receive a full 5-section technical proposal in under 60 seconds. SAM.gov + Claude pipeline. Planned Q2 2026.</p>
        <div class="project-card-tags">
          <span class="project-card-tag">Next.js</span>
          <span class="project-card-tag">Claude AI</span>
          <span class="project-card-tag">SAM.gov</span>
          <span class="project-card-tag">Stripe</span>
        </div>
        <span class="project-card-status status-planned">Coming Soon</span>
      </div>
```

- [ ] **Step 5: Verify in browser**

Open `index.html`. Scroll to "More Work" section.

Expected:
- Journal Digitization shows "Work in Progress" badge (orange dot) with updated description mentioning ~40% complete
- AI Proposal Writer shows "Coming Soon" badge (gray dot) with updated description mentioning Q2 2026

- [ ] **Step 6: Commit**

```bash
cd /Users/bossmonkey/projects/Galvanize-Designs
git add index.html
git commit -m "feat: update WIP project cards with honest status and descriptions"
```

---

## Task 3: Create recon-ai.html — Case Study Page

**Files:**
- Create: `recon-ai.html`

This is the full standalone case study. It uses the exact same CSS variable system as `index.html`. The entire file is self-contained (inline styles).

- [ ] **Step 1: Create recon-ai.html with the full content**

Create `/Users/bossmonkey/projects/Galvanize-Designs/recon-ai.html` with this exact content:

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GovOpps AI Recon — Case Study | GalvanizeDesigns</title>
<meta name="description" content="How Gray Hodge built a federal contract intelligence platform that replaced $18,000/year enterprise software for $15/month using Next.js, Supabase, and Claude AI.">
<meta property="og:title" content="GovOpps AI Recon — Case Study">
<meta property="og:description" content="From idea to live beta: building AI-powered GovCon intelligence for $15/month.">
<meta property="og:type" content="article">
<style>
  :root {
    --navy: #060d1a;
    --navy-mid: #0a0f1e;
    --navy-card: #0f1829;
    --navy-border: #1e293b;
    --slate-dim: #334155;
    --slate-mid: #475569;
    --slate: #64748b;
    --slate-light: #94a3b8;
    --text-muted: #cbd5e1;
    --text: #f1f5f9;
    --orange: #f97316;
    --orange-dark: #ea580c;
    --green: #10b981;
    --purple: #8b5cf6;
    --blue: #3b82f6;
    --amber: #f59e0b;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body {
    background: var(--navy);
    color: var(--text);
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif;
    line-height: 1.6;
    overflow-x: hidden;
  }

  /* ── NAV ── */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    background: rgba(6, 13, 26, 0.92);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--navy-border);
    padding: 0 32px;
    height: 64px;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }
  .nav-brand {
    display: flex;
    align-items: center;
    gap: 12px;
    text-decoration: none;
  }
  .nav-logo {
    width: 36px; height: 36px;
    background: linear-gradient(135deg, var(--orange), var(--orange-dark));
    border-radius: 9px;
    display: flex; align-items: center; justify-content: center;
    font-size: 18px;
  }
  .nav-name {
    font-size: 16px;
    font-weight: 700;
    color: var(--text);
    letter-spacing: -0.3px;
  }
  .nav-name span { color: var(--orange); }
  .nav-links {
    display: flex;
    align-items: center;
    gap: 8px;
    list-style: none;
  }
  .nav-links a {
    color: var(--slate-light);
    text-decoration: none;
    font-size: 14px;
    font-weight: 500;
    padding: 8px 14px;
    border-radius: 8px;
    transition: color 0.2s, background 0.2s;
  }
  .nav-links a:hover { color: var(--text); background: rgba(255,255,255,0.05); }
  .nav-cta {
    background: var(--orange) !important;
    color: var(--navy) !important;
    font-weight: 700 !important;
    border-radius: 8px;
  }
  .nav-cta:hover { background: var(--orange-dark) !important; }

  /* ── LAYOUT ── */
  .container {
    max-width: 860px;
    margin: 0 auto;
    padding: 0 24px;
  }
  section { padding: 80px 0; }

  /* ── BUTTONS ── */
  .btn-primary {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: var(--orange);
    color: var(--navy);
    font-weight: 700;
    font-size: 15px;
    padding: 12px 24px;
    border-radius: 10px;
    text-decoration: none;
    transition: background 0.2s, transform 0.15s;
  }
  .btn-primary:hover { background: var(--orange-dark); transform: translateY(-1px); }
  .btn-secondary {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: transparent;
    color: var(--text);
    font-weight: 600;
    font-size: 15px;
    padding: 12px 24px;
    border-radius: 10px;
    border: 1px solid var(--navy-border);
    text-decoration: none;
    transition: border-color 0.2s, background 0.2s;
  }
  .btn-secondary:hover { border-color: var(--slate); background: rgba(255,255,255,0.04); }

  /* ── TECH TAGS ── */
  .tech-tags { display: flex; flex-wrap: wrap; gap: 8px; margin: 24px 0; }
  .tech-tag {
    background: var(--navy-card);
    border: 1px solid var(--navy-border);
    color: var(--slate-light);
    font-size: 12px;
    font-weight: 600;
    padding: 5px 12px;
    border-radius: 20px;
    letter-spacing: 0.02em;
  }

  /* ── HERO ── */
  .case-hero {
    padding: 140px 0 80px;
    background: var(--navy);
    border-bottom: 1px solid var(--navy-border);
  }
  .back-link {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    color: var(--slate);
    font-size: 14px;
    font-weight: 500;
    text-decoration: none;
    margin-bottom: 32px;
    transition: color 0.2s;
  }
  .back-link:hover { color: var(--text); }
  .case-eyebrow {
    font-size: 12px;
    font-weight: 700;
    color: var(--orange);
    letter-spacing: 0.12em;
    text-transform: uppercase;
    margin-bottom: 16px;
  }
  .case-title {
    font-size: clamp(32px, 6vw, 56px);
    font-weight: 900;
    letter-spacing: -1.5px;
    line-height: 1.1;
    margin-bottom: 24px;
  }
  .case-title span { color: var(--orange); }
  .case-tagline {
    font-size: 18px;
    color: var(--slate-light);
    max-width: 600px;
    line-height: 1.6;
    margin-bottom: 36px;
  }
  .case-meta {
    display: flex;
    flex-wrap: wrap;
    gap: 24px;
    margin-top: 40px;
    padding-top: 40px;
    border-top: 1px solid var(--navy-border);
  }
  .case-meta-item { display: flex; flex-direction: column; gap: 4px; }
  .case-meta-label { font-size: 11px; font-weight: 700; color: var(--slate); text-transform: uppercase; letter-spacing: 0.1em; }
  .case-meta-value { font-size: 15px; font-weight: 600; color: var(--text); }

  /* ── SECTION HEADINGS ── */
  .section-label {
    font-size: 11px;
    font-weight: 700;
    color: var(--orange);
    letter-spacing: 0.12em;
    text-transform: uppercase;
    margin-bottom: 12px;
  }
  .section-heading {
    font-size: clamp(24px, 4vw, 36px);
    font-weight: 800;
    letter-spacing: -0.8px;
    line-height: 1.2;
    margin-bottom: 20px;
  }
  .section-body {
    font-size: 16px;
    color: var(--text-muted);
    line-height: 1.75;
    margin-bottom: 24px;
  }
  .section-body + .section-body { margin-top: -8px; }

  /* ── CARDS ── */
  .card {
    background: var(--navy-card);
    border: 1px solid var(--navy-border);
    border-radius: 14px;
    padding: 28px;
    margin-bottom: 16px;
  }
  .card-title {
    font-size: 16px;
    font-weight: 700;
    margin-bottom: 8px;
    color: var(--text);
  }
  .card-body {
    font-size: 14px;
    color: var(--slate-light);
    line-height: 1.65;
  }

  /* ── ARCHITECTURE DIAGRAM ── */
  .arch-diagram {
    background: var(--navy-card);
    border: 1px solid var(--navy-border);
    border-radius: 14px;
    padding: 32px;
    margin: 32px 0;
    font-family: 'SF Mono', 'Fira Code', 'Fira Mono', monospace;
  }
  .arch-layer {
    display: flex;
    align-items: flex-start;
    gap: 16px;
    padding: 16px 0;
    border-bottom: 1px solid var(--navy-border);
  }
  .arch-layer:last-child { border-bottom: none; }
  .arch-layer-arrow {
    font-size: 18px;
    color: var(--orange);
    margin-top: 2px;
    flex-shrink: 0;
  }
  .arch-layer-name {
    font-size: 14px;
    font-weight: 700;
    color: var(--text);
    min-width: 220px;
  }
  .arch-layer-desc {
    font-size: 13px;
    color: var(--slate);
    line-height: 1.6;
  }

  /* ── SPRINT CARDS ── */
  .sprint-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 16px;
    margin-top: 32px;
  }
  .sprint-card {
    background: var(--navy-card);
    border: 1px solid var(--navy-border);
    border-radius: 14px;
    padding: 24px;
  }
  .sprint-number {
    font-size: 11px;
    font-weight: 700;
    color: var(--orange);
    letter-spacing: 0.12em;
    text-transform: uppercase;
    margin-bottom: 8px;
  }
  .sprint-title {
    font-size: 16px;
    font-weight: 700;
    margin-bottom: 10px;
  }
  .sprint-desc {
    font-size: 13px;
    color: var(--slate-light);
    line-height: 1.6;
    margin-bottom: 12px;
  }
  .sprint-learning {
    font-size: 12px;
    color: var(--orange);
    font-style: italic;
    border-left: 2px solid var(--orange);
    padding-left: 10px;
    line-height: 1.5;
  }

  /* ── RESULTS TABLE ── */
  .results-table {
    width: 100%;
    border-collapse: collapse;
    margin: 32px 0;
    font-size: 15px;
  }
  .results-table th {
    text-align: left;
    font-size: 11px;
    font-weight: 700;
    color: var(--slate);
    text-transform: uppercase;
    letter-spacing: 0.1em;
    padding: 12px 16px;
    border-bottom: 1px solid var(--navy-border);
  }
  .results-table td {
    padding: 14px 16px;
    border-bottom: 1px solid var(--navy-border);
    color: var(--text-muted);
  }
  .results-table td:first-child { color: var(--text); font-weight: 500; }
  .results-table td.highlight { color: var(--green); font-weight: 700; }
  .results-table tr:last-child td { border-bottom: none; }

  /* ── WHAT'S NEXT ── */
  .next-list {
    list-style: none;
    margin-top: 24px;
    display: flex;
    flex-direction: column;
    gap: 12px;
  }
  .next-list li {
    display: flex;
    align-items: flex-start;
    gap: 12px;
    font-size: 15px;
    color: var(--text-muted);
    line-height: 1.5;
  }
  .next-list li::before {
    content: '→';
    color: var(--orange);
    font-weight: 700;
    flex-shrink: 0;
    margin-top: 1px;
  }

  /* ── FOOTER ── */
  footer {
    background: var(--navy-mid);
    border-top: 1px solid var(--navy-border);
    padding: 40px 32px;
    text-align: center;
  }
  .footer-brand { font-size: 16px; font-weight: 700; color: var(--text); margin-bottom: 8px; }
  .footer-copy { font-size: 13px; color: var(--slate); }

  /* ── RESPONSIVE ── */
  @media (max-width: 640px) {
    nav { padding: 0 16px; }
    .nav-links li:not(:last-child) { display: none; }
    section { padding: 60px 0; }
    .case-hero { padding: 100px 0 60px; }
    .arch-layer { flex-direction: column; gap: 8px; }
    .arch-layer-name { min-width: auto; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <a href="index.html" class="nav-brand">
    <div class="nav-logo">⚡</div>
    <div class="nav-name">Galvanize<span>Designs</span></div>
  </a>
  <ul class="nav-links">
    <li><a href="index.html">&larr; Portfolio</a></li>
    <li><a href="https://govopps-ai-recon.pages.dev" target="_blank" rel="noopener" class="nav-cta">View Live App</a></li>
  </ul>
</nav>

<!-- HERO -->
<section class="case-hero">
  <div class="container">
    <a href="index.html" class="back-link">&larr; Back to Portfolio</a>
    <p class="case-eyebrow">Case Study &middot; GovTech &middot; AI</p>
    <h1 class="case-title">GovOpps <span>AI Recon</span></h1>
    <p class="case-tagline">Federal contract intelligence that replaced $18,000/year enterprise software for $15/month — built in 6 sprints.</p>

    <div class="tech-tags">
      <span class="tech-tag">Next.js 15</span>
      <span class="tech-tag">TypeScript</span>
      <span class="tech-tag">Supabase</span>
      <span class="tech-tag">Claude AI</span>
      <span class="tech-tag">SAM.gov API</span>
      <span class="tech-tag">Cloudflare Pages</span>
      <span class="tech-tag">Row Level Security</span>
    </div>

    <div style="display:flex;gap:16px;flex-wrap:wrap;margin-top:8px;">
      <a href="https://govopps-ai-recon.pages.dev" class="btn-primary" target="_blank" rel="noopener">View Live App &rarr;</a>
      <a href="index.html" class="btn-secondary">&larr; Back to Portfolio</a>
    </div>

    <div class="case-meta">
      <div class="case-meta-item">
        <span class="case-meta-label">Status</span>
        <span class="case-meta-value">Live Beta</span>
      </div>
      <div class="case-meta-item">
        <span class="case-meta-label">Timeline</span>
        <span class="case-meta-value">6 Sprints</span>
      </div>
      <div class="case-meta-item">
        <span class="case-meta-label">Monthly Cost</span>
        <span class="case-meta-value">$15/mo vs $1,500/mo</span>
      </div>
      <div class="case-meta-item">
        <span class="case-meta-label">Data Source</span>
        <span class="case-meta-value">SAM.gov (live)</span>
      </div>
    </div>
  </div>
</section>

<!-- THE PROBLEM -->
<section style="background: var(--navy);">
  <div class="container">
    <p class="section-label">The Problem</p>
    <h2 class="section-heading">Small GovCon firms were locked out.</h2>
    <p class="section-body">
      Government contracting is a $700 billion/year market. But the tools to compete in it — GovWin IQ, Deltek GovWin, Bloomberg Government — cost $1,000–$1,500/month. That pricing excludes every small business, veteran-owned firm, and solo contractor who could otherwise compete for federal work.
    </p>
    <p class="section-body">
      SAM.gov publishes every federal contract opportunity for free. The data is public. The problem isn't access — it's signal-to-noise. A contractor logging into SAM.gov raw faces thousands of irrelevant listings with no scoring, no filtering by capability, and no AI-assisted analysis.
    </p>
    <p class="section-body">
      The opportunity: build the intelligence layer on top of public data. Use Claude AI for scoring and summarization. Charge $15/month instead of $1,500.
    </p>
  </div>
</section>

<!-- ARCHITECTURE -->
<section style="background: var(--navy-mid); border-top: 1px solid var(--navy-border);">
  <div class="container">
    <p class="section-label">Architecture</p>
    <h2 class="section-heading">How the system is built.</h2>
    <p class="section-body">
      Five layers, each with a single responsibility. The data flows from SAM.gov through AI scoring to a user-specific filtered dashboard, with every user's data isolated at the database level via Row Level Security.
    </p>

    <div class="arch-diagram">
      <div class="arch-layer">
        <span class="arch-layer-arrow">①</span>
        <div>
          <div class="arch-layer-name">SAM.gov API → Opportunity Ingestion</div>
          <div class="arch-layer-desc">Pulls live federal contract opportunities from the public SAM.gov API on demand. Deduplicates by NOTICE_ID before writing to Supabase.</div>
        </div>
      </div>
      <div class="arch-layer">
        <span class="arch-layer-arrow">②</span>
        <div>
          <div class="arch-layer-name">Next.js 15 App Router (Cloudflare Pages)</div>
          <div class="arch-layer-desc">Static-export Next.js app served from Cloudflare's global edge network. App Router handles server components, client interactivity, and API routes. Zero cold starts.</div>
        </div>
      </div>
      <div class="arch-layer">
        <span class="arch-layer-arrow">③</span>
        <div>
          <div class="arch-layer-name">Supabase (PostgreSQL + Auth + RLS)</div>
          <div class="arch-layer-desc">Stores opportunities, scores, and user profiles. Row Level Security (RLS) policies enforce strict user data isolation — no user can access another user's saved opportunities or scores. Supabase Auth handles JWTs.</div>
        </div>
      </div>
      <div class="arch-layer">
        <span class="arch-layer-arrow">④</span>
        <div>
          <div class="arch-layer-name">Claude AI (Anthropic) — Scoring + Summarization</div>
          <div class="arch-layer-desc">Each opportunity is scored across 6 dimensions: relevance, win probability, competition level, value alignment, past performance match, and set-aside eligibility. Claude also generates a plain-English opportunity summary and identifies teaming partners.</div>
        </div>
      </div>
      <div class="arch-layer">
        <span class="arch-layer-arrow">⑤</span>
        <div>
          <div class="arch-layer-name">User Dashboard — Filtered, Scored, Actionable</div>
          <div class="arch-layer-desc">Users see only opportunities relevant to their company profile. Sortable by AI score, value, deadline, and agency. One-click to view full scoring breakdown or begin a proposal draft.</div>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-title">Why these technologies?</div>
      <div class="card-body">
        <strong style="color:var(--text);">Next.js + Cloudflare Pages:</strong> Static export with edge delivery means sub-100ms load times globally with zero infrastructure to manage.<br><br>
        <strong style="color:var(--text);">Supabase:</strong> Postgres with built-in auth and RLS policies. The security model required per-user data isolation — RLS enforces this at the database level, not the application layer. You can't accidentally leak data with a bad query.<br><br>
        <strong style="color:var(--text);">Claude AI:</strong> Anthropic's models handle nuanced government contracting language better than GPT alternatives in early testing. The 6-dimension scoring rubric required a model that could reason across multiple criteria simultaneously.
      </div>
    </div>
  </div>
</section>

<!-- BUILD PROCESS -->
<section style="background: var(--navy);">
  <div class="container">
    <p class="section-label">Build Process</p>
    <h2 class="section-heading">Six sprints. One live product.</h2>
    <p class="section-body">
      Each sprint had a clear deliverable and a hard cutoff. The goal was always working software — not perfect software.
    </p>

    <div class="sprint-grid">
      <div class="sprint-card">
        <div class="sprint-number">Sprint 1</div>
        <div class="sprint-title">Foundation</div>
        <div class="sprint-desc">Next.js 15 scaffold, Supabase schema design, initial SAM.gov API integration. Established the data model: opportunities, scores, user_profiles.</div>
        <div class="sprint-learning">SAM.gov's API rate limits required a caching layer earlier than planned.</div>
      </div>
      <div class="sprint-card">
        <div class="sprint-number">Sprint 2</div>
        <div class="sprint-title">Opportunity Pipeline</div>
        <div class="sprint-desc">Built the ingestion pipeline — fetch, deduplicate by NOTICE_ID, normalize fields, store. First real data in the database.</div>
        <div class="sprint-learning">Deduplication logic had to account for SAM.gov modifying existing notices, not just adding new ones.</div>
      </div>
      <div class="sprint-card">
        <div class="sprint-number">Sprint 3</div>
        <div class="sprint-title">AI Scoring</div>
        <div class="sprint-desc">Claude integration, 6-dimension scoring rubric, prompt engineering for consistent JSON output. Each opportunity gets a composite score and per-dimension breakdown.</div>
        <div class="sprint-learning">Getting Claude to return consistent JSON required explicit schema definition in the system prompt.</div>
      </div>
      <div class="sprint-card">
        <div class="sprint-number">Sprint 4</div>
        <div class="sprint-title">Auth + Dashboard</div>
        <div class="sprint-desc">Supabase Auth, RLS policies, user profile setup, filtered opportunity views. Users now see only what's relevant to their company capabilities.</div>
        <div class="sprint-learning">Writing correct RLS policies required understanding Supabase's auth.uid() function and testing with multiple accounts.</div>
      </div>
      <div class="sprint-card">
        <div class="sprint-number">Sprint 5</div>
        <div class="sprint-title">Security Hardening</div>
        <div class="sprint-desc">Discovered IDOR (Insecure Direct Object Reference) vulnerabilities — users could access other users' data by modifying URL parameters. Patched at the API route level and reinforced RLS policies.</div>
        <div class="sprint-learning">IDOR is easy to miss in fast-moving builds. Systematic testing of every API endpoint with a second test account is mandatory before any public beta.</div>
      </div>
      <div class="sprint-card">
        <div class="sprint-number">Sprint 6</div>
        <div class="sprint-title">Beta Launch</div>
        <div class="sprint-desc">Cloudflare Pages deployment, onboarded first beta user (Zach, Hodge Group Investments &amp; Contracting LLC). Collecting feedback on SAM.gov refresh cadence and AI scoring accuracy.</div>
        <div class="sprint-learning">Real users find edge cases in minutes that weeks of solo testing miss.</div>
      </div>
    </div>
  </div>
</section>

<!-- RESULTS -->
<section style="background: var(--navy-mid); border-top: 1px solid var(--navy-border);">
  <div class="container">
    <p class="section-label">Results</p>
    <h2 class="section-heading">What it replaced. What it costs.</h2>

    <table class="results-table">
      <thead>
        <tr>
          <th>Metric</th>
          <th>Enterprise (GovWin IQ)</th>
          <th>GovOpps AI Recon</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Monthly cost</td>
          <td>$1,500/mo</td>
          <td class="highlight">$15/mo</td>
        </tr>
        <tr>
          <td>Annual cost</td>
          <td>$18,000/yr</td>
          <td class="highlight">$180/yr</td>
        </tr>
        <tr>
          <td>AI-powered scoring</td>
          <td>None</td>
          <td class="highlight">6-dimension Claude AI</td>
        </tr>
        <tr>
          <td>Time to find relevant opps</td>
          <td>2–3 hours manual</td>
          <td class="highlight">&lt; 5 minutes</td>
        </tr>
        <tr>
          <td>Data source</td>
          <td>Proprietary database</td>
          <td class="highlight">SAM.gov (official, live)</td>
        </tr>
        <tr>
          <td>Beta users</td>
          <td>—</td>
          <td class="highlight">1 (Hodge Group Investments)</td>
        </tr>
      </tbody>
    </table>
  </div>
</section>

<!-- WHAT'S NEXT -->
<section style="background: var(--navy);">
  <div class="container">
    <p class="section-label">What's Next</p>
    <h2 class="section-heading">Sprint 7 and beyond.</h2>
    <p class="section-body">The platform is live and being used. Here's what's on the roadmap:</p>

    <ul class="next-list">
      <li>Fix remaining IDOR vulnerabilities before onboarding second beta user</li>
      <li>Sprint 7: AI Proposal Writer — paste SOW, get full 5-section proposal in 60 seconds</li>
      <li>Pricing page and paid tier (target: $15/mo individual, $49/mo team)</li>
      <li>Open beta Q2 2026</li>
      <li>Teaming partner identification — match contractors by NAICS, certifications, past performance</li>
    </ul>

    <div style="margin-top:48px;display:flex;gap:16px;flex-wrap:wrap;">
      <a href="https://govopps-ai-recon.pages.dev" class="btn-primary" target="_blank" rel="noopener">View Live App &rarr;</a>
      <a href="index.html" class="btn-secondary">&larr; Back to Portfolio</a>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-brand">GalvanizeDesigns.com</div>
  <p class="footer-copy">Built by Gray Hodge &mdash; AI-powered software that wins.</p>
</footer>

</body>
</html>
```

- [ ] **Step 2: Verify recon-ai.html in browser**

Open `recon-ai.html` directly in a browser.

Expected:
- Fixed nav with "← Portfolio" link and "View Live App" orange CTA
- Hero section with title, tagline, tech badges, meta strip (Status, Timeline, Cost, Data Source)
- 5 content sections: The Problem, Architecture, Build Process (6 sprint cards), Results (table), What's Next
- Footer matches index.html
- Dark navy background throughout — visually consistent with index.html
- "← Back to Portfolio" links navigate to index.html

- [ ] **Step 3: Verify "Read Full Case Study →" link on index.html**

Open `index.html`, scroll to Recon AI section, click "Read Full Case Study →".

Expected: Opens recon-ai.html. Back button returns to index.html.

- [ ] **Step 4: Commit**

```bash
cd /Users/bossmonkey/projects/Galvanize-Designs
git add recon-ai.html
git commit -m "feat: add GovOpps AI Recon deep case study page"
```

---

## Task 4: Push and Verify Live

**Files:**
- No file changes — deploy only

- [ ] **Step 1: Push to GitHub Pages**

```bash
cd /Users/bossmonkey/projects/Galvanize-Designs
git push origin master
```

Expected output: `master -> master` push confirmation.

- [ ] **Step 2: Wait for GitHub Pages to deploy**

GitHub Pages deploys within ~60 seconds of a push.

- [ ] **Step 3: Verify live at GitHub Pages**

Open `https://gradyhodge.github.io/Galvanize-Designs/` in a browser.

Expected:
- "Read Full Case Study →" button visible on Recon AI section
- Journal Digitization shows "Work in Progress" badge
- AI Proposal Writer shows "Coming Soon" badge

- [ ] **Step 4: Verify case study page live**

Open `https://gradyhodge.github.io/Galvanize-Designs/recon-ai.html`

Expected: Full case study page loads. All sections visible. Back link returns to portfolio.
