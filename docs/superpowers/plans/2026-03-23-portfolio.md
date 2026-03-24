# Portfolio Website Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a 5-page static HTML/CSS designer portfolio deployed on GitHub Pages with a Bold & Modern dark theme.

**Architecture:** Plain HTML pages share a single CSS file (`css/style.css`) for all styling. Navigation is repeated in each page with an `active` class on the current page's link. No JavaScript, no build tools, no frameworks.

**Tech Stack:** HTML5, CSS3 (mobile-first, single 768px breakpoint), Google Fonts (Montserrat + Inter), GitHub Pages

---

## File Map

| File | Purpose |
|------|---------|
| `css/style.css` | All shared styles: reset, typography, colors, nav, footer, buttons, responsive |
| `index.html` | Hero page — name, tagline, CTA |
| `about.html` | About me — photo placeholder, bio, highlights |
| `skills.html` | Skills grid — pill badges by category |
| `projects.html` | Work gallery — project cards grid |
| `contact.html` | Contact — email and social links |
| `images/` | Empty folder for future photos (add `.gitkeep`) |

---

## Task 1: Project Scaffolding

**Files:**
- Create: `css/style.css`
- Create: `images/.gitkeep`

- [ ] **Step 1: Create the folder structure**

```bash
mkdir -p css images
touch images/.gitkeep
```

- [ ] **Step 2: Create `css/style.css` with reset, variables, and base typography**

```css
/* =====================
   CSS Variables
   ===================== */
:root {
  --bg:        #111111;
  --bg-card:   #1e1e1e;
  --border:    #333333;
  --text:      #ffffff;
  --text-muted:#aaaaaa;
  --accent:    #ff4757;
  --accent-hover: #ff6b78;
}

/* =====================
   Reset
   ===================== */
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

/* =====================
   Base
   ===================== */
html {
  font-size: 16px;
}

body {
  background-color: var(--bg);
  color: var(--text);
  font-family: 'Inter', sans-serif;
  font-weight: 400;
  line-height: 1.6;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* =====================
   Typography
   ===================== */
h1 { font-size: 3rem;   font-family: 'Montserrat', sans-serif; font-weight: 900; }
h2 { font-size: 2rem;   font-family: 'Montserrat', sans-serif; font-weight: 700; }
h3 { font-size: 1.25rem;font-family: 'Montserrat', sans-serif; font-weight: 700; }
p  { font-size: 1rem; }
small, .label { font-size: 0.85rem; }

a {
  color: var(--accent);
  text-decoration: none;
  transition: color 0.2s;
}
a:hover { color: var(--accent-hover); }

/* =====================
   Layout
   ===================== */
main {
  flex: 1;
  padding-top: 70px; /* offset for fixed nav */
}

.container {
  max-width: 960px;
  margin: 0 auto;
  padding: 0 1.5rem;
}

/* =====================
   Navigation
   ===================== */
nav {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  height: 60px;
  background: var(--bg);
  border-bottom: 1px solid var(--border);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 1.5rem;
  z-index: 100;
}

.nav-brand {
  font-family: 'Montserrat', sans-serif;
  font-weight: 900;
  font-size: 1.1rem;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: var(--accent);
  text-decoration: none;
}
.nav-brand:hover { color: var(--accent-hover); }

.nav-links {
  display: flex;
  gap: 2rem;
  list-style: none;
}

.nav-links a {
  color: var(--text-muted);
  font-size: 0.9rem;
  letter-spacing: 0.5px;
}
.nav-links a:hover,
.nav-links a.active {
  color: var(--accent);
  font-weight: 700;
}

/* Mobile nav */
@media (max-width: 768px) {
  nav {
    flex-direction: column;
    height: auto;
    padding: 1rem 1.5rem;
    gap: 0.75rem;
  }
  main { padding-top: 110px; }
  .nav-links { gap: 1rem; flex-wrap: wrap; justify-content: center; }
}

/* =====================
   Footer
   ===================== */
footer {
  background: var(--bg);
  border-top: 1px solid var(--border);
  text-align: center;
  padding: 1.5rem;
  color: var(--text-muted);
  font-size: 0.85rem;
}

/* =====================
   Button
   ===================== */
.btn {
  display: inline-block;
  background: var(--accent);
  color: #fff;
  font-family: 'Montserrat', sans-serif;
  font-weight: 700;
  font-size: 0.9rem;
  letter-spacing: 1px;
  padding: 0.75rem 2rem;
  text-decoration: none;
  transition: background 0.2s;
}
.btn:hover { background: var(--accent-hover); color: #fff; }

/* =====================
   Section padding
   ===================== */
.section {
  padding: 4rem 0;
}

/* =====================
   Image placeholder
   ===================== */
.img-placeholder {
  background: var(--border);
  display: block;
  width: 100%;
}
```

- [ ] **Step 3: Verify the file was created**

```bash
cat css/style.css | head -20
```
Expected: `:root {` variables block visible.

- [ ] **Step 4: Commit**

```bash
git add css/style.css images/.gitkeep
git commit -m "feat: add shared CSS foundation and project scaffolding"
```

---

## Task 2: index.html — Hero Page

**Files:**
- Create: `index.html`

- [ ] **Step 1: Create `index.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Galvanize Designs</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@700;900&family=Inter:wght@400&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="css/style.css">
  <style>
    .hero {
      min-height: calc(100vh - 60px);
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 2rem 1.5rem;
    }
    .hero-content h1 {
      text-transform: uppercase;
      letter-spacing: 4px;
      margin-bottom: 0.5rem;
    }
    .hero-tagline {
      font-size: 1.1rem;
      color: var(--text-muted);
      letter-spacing: 2px;
      margin-bottom: 0.25rem;
    }
    .hero-sub {
      font-size: 0.95rem;
      color: var(--text-muted);
      margin-bottom: 2.5rem;
    }
  </style>
</head>
<body>

  <nav>
    <a href="index.html" class="nav-brand">Galvanize Designs</a>
    <ul class="nav-links">
      <li><a href="about.html">About</a></li>
      <li><a href="skills.html">Skills</a></li>
      <li><a href="projects.html">Projects</a></li>
      <li><a href="contact.html">Contact</a></li>
    </ul>
  </nav>

  <main>
    <section class="hero">
      <div class="hero-content">
        <h1>Your Name</h1>
        <p class="hero-tagline">Creative Designer</p>
        <p class="hero-sub">Crafting bold visual experiences</p>
        <a href="projects.html" class="btn">View My Work &rarr;</a>
      </div>
    </section>
  </main>

  <footer>
    <p>&copy; 2026 Galvanize Designs. All rights reserved.</p>
  </footer>

</body>
</html>
```

- [ ] **Step 2: Open in browser and verify**

```bash
open index.html
```

Expected: Dark background, large name centered, red "View My Work →" button, fixed nav at top.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add hero page (index.html)"
```

---

## Task 3: about.html — About Me

**Files:**
- Create: `about.html`

- [ ] **Step 1: Create `about.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>About — Galvanize Designs</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@700;900&family=Inter:wght@400&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="css/style.css">
  <style>
    .about-grid {
      display: grid;
      grid-template-columns: 200px 1fr;
      gap: 3rem;
      align-items: start;
    }
    .about-photo {
      width: 200px;
      height: 200px;
      border-radius: 50%;
      overflow: hidden;
    }
    .about-photo .img-placeholder {
      height: 200px;
    }
    .about-photo img {
      width: 200px;
      height: 200px;
      object-fit: cover;
      border-radius: 50%;
      display: block;
    }
    .highlights {
      display: flex;
      gap: 2rem;
      margin-top: 2rem;
      flex-wrap: wrap;
    }
    .highlight {
      border-left: 3px solid var(--accent);
      padding-left: 1rem;
    }
    .highlight .label {
      color: var(--text-muted);
      display: block;
      margin-bottom: 0.25rem;
      text-transform: uppercase;
      letter-spacing: 1px;
    }
    @media (max-width: 768px) {
      .about-grid {
        grid-template-columns: 1fr;
      }
      .about-photo {
        margin: 0 auto;
      }
    }
  </style>
</head>
<body>

  <nav>
    <a href="index.html" class="nav-brand">Galvanize Designs</a>
    <ul class="nav-links">
      <li><a href="about.html" class="active">About</a></li>
      <li><a href="skills.html">Skills</a></li>
      <li><a href="projects.html">Projects</a></li>
      <li><a href="contact.html">Contact</a></li>
    </ul>
  </nav>

  <main>
    <div class="container section">
      <h2 style="margin-bottom:2.5rem">About Me</h2>
      <div class="about-grid">
        <div class="about-photo">
          <!-- Replace with: <img src="images/profile.jpg" alt="Profile photo of [Your Name]"> -->
          <div class="img-placeholder" style="height:200px;border-radius:50%"></div>
        </div>
        <div class="about-text">
          <p style="margin-bottom:1rem">
            Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor
            incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
            exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.
          </p>
          <p>
            Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu
            fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident.
          </p>
          <div class="highlights">
            <div class="highlight">
              <span class="label">Experience</span>
              <strong>X+ Years</strong>
            </div>
            <div class="highlight">
              <span class="label">Philosophy</span>
              <strong>Design with intent</strong>
            </div>
            <div class="highlight">
              <span class="label">Interests</span>
              <strong>Typography, Color, Motion</strong>
            </div>
          </div>
        </div>
      </div>
    </div>
  </main>

  <footer>
    <p>&copy; 2026 Galvanize Designs. All rights reserved.</p>
  </footer>

</body>
</html>
```

- [ ] **Step 2: Open in browser and verify**

```bash
open about.html
```

Expected: Photo placeholder (gray circle), two-column layout on desktop, bio text, highlights with red left border. "About" nav link is red/bold.

- [ ] **Step 3: Commit**

```bash
git add about.html
git commit -m "feat: add about page"
```

---

## Task 4: skills.html — Skills & Tools

**Files:**
- Create: `skills.html`

- [ ] **Step 1: Create `skills.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Skills — Galvanize Designs</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@700;900&family=Inter:wght@400&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="css/style.css">
  <style>
    .skills-category {
      margin-bottom: 3rem;
    }
    .skills-category h3 {
      color: var(--text-muted);
      font-size: 0.85rem;
      text-transform: uppercase;
      letter-spacing: 2px;
      margin-bottom: 1rem;
      border-bottom: 1px solid var(--border);
      padding-bottom: 0.5rem;
    }
    .skills-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 0.75rem;
    }
    .skill-pill {
      border: 1px solid var(--accent);
      color: var(--text);
      padding: 0.5rem 1rem;
      font-size: 0.9rem;
      text-align: center;
      border-radius: 999px;
    }
    @media (max-width: 768px) {
      .skills-grid { grid-template-columns: repeat(2, 1fr); }
    }
  </style>
</head>
<body>

  <nav>
    <a href="index.html" class="nav-brand">Galvanize Designs</a>
    <ul class="nav-links">
      <li><a href="about.html">About</a></li>
      <li><a href="skills.html" class="active">Skills</a></li>
      <li><a href="projects.html">Projects</a></li>
      <li><a href="contact.html">Contact</a></li>
    </ul>
  </nav>

  <main>
    <div class="container section">
      <h2 style="margin-bottom:2.5rem">Skills &amp; Tools</h2>

      <div class="skills-category">
        <h3>Design Tools</h3>
        <div class="skills-grid">
          <span class="skill-pill">Figma</span>
          <span class="skill-pill">Photoshop</span>
          <span class="skill-pill">Illustrator</span>
          <span class="skill-pill">Canva</span>
          <span class="skill-pill">InDesign</span>
          <span class="skill-pill">Sketch</span>
        </div>
      </div>

      <div class="skills-category">
        <h3>Design Skills</h3>
        <div class="skills-grid">
          <span class="skill-pill">Typography</span>
          <span class="skill-pill">Color Theory</span>
          <span class="skill-pill">Brand Identity</span>
          <span class="skill-pill">UI / UX</span>
          <span class="skill-pill">Layout Design</span>
          <span class="skill-pill">Iconography</span>
        </div>
      </div>

      <div class="skills-category">
        <h3>Soft Skills</h3>
        <div class="skills-grid">
          <span class="skill-pill">Communication</span>
          <span class="skill-pill">Collaboration</span>
          <span class="skill-pill">Problem Solving</span>
          <span class="skill-pill">Time Management</span>
        </div>
      </div>
    </div>
  </main>

  <footer>
    <p>&copy; 2026 Galvanize Designs. All rights reserved.</p>
  </footer>

</body>
</html>
```

- [ ] **Step 2: Open in browser and verify**

```bash
open skills.html
```

Expected: Three labeled sections, pill badges with red border in a 3-column grid. "Skills" nav link is red/bold.

- [ ] **Step 3: Commit**

```bash
git add skills.html
git commit -m "feat: add skills page"
```

---

## Task 5: projects.html — Work Gallery

**Files:**
- Create: `projects.html`

- [ ] **Step 1: Create `projects.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Projects — Galvanize Designs</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@700;900&family=Inter:wght@400&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="css/style.css">
  <style>
    .projects-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 1.5rem;
    }
    .project-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      overflow: hidden;
    }
    .project-card.coming-soon {
      border-style: dashed;
      display: flex;
      align-items: center;
      justify-content: center;
      min-height: 200px;
      color: var(--text-muted);
      font-size: 0.9rem;
      letter-spacing: 1px;
    }
    .project-img {
      width: 100%;
      aspect-ratio: 4 / 3;
      background: var(--border);
    }
    .project-img img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }
    .project-body {
      padding: 1.25rem;
    }
    .project-body h3 {
      margin-bottom: 0.4rem;
    }
    .project-body p {
      color: var(--text-muted);
      font-size: 0.9rem;
    }
    @media (max-width: 768px) {
      .projects-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

  <nav>
    <a href="index.html" class="nav-brand">Galvanize Designs</a>
    <ul class="nav-links">
      <li><a href="about.html">About</a></li>
      <li><a href="skills.html">Skills</a></li>
      <li><a href="projects.html" class="active">Projects</a></li>
      <li><a href="contact.html">Contact</a></li>
    </ul>
  </nav>

  <main>
    <div class="container section">
      <h2 style="margin-bottom:2.5rem">Projects</h2>
      <div class="projects-grid">

        <div class="project-card">
          <!-- Replace img-placeholder with: <img src="images/project-1.jpg" alt="Project One preview"> -->
          <div class="project-img img-placeholder"></div>
          <div class="project-body">
            <h3>Project One</h3>
            <p>Short description of this project and what it involved.</p>
          </div>
        </div>

        <div class="project-card">
          <div class="project-img img-placeholder"></div>
          <div class="project-body">
            <h3>Project Two</h3>
            <p>Short description of this project and what it involved.</p>
          </div>
        </div>

        <div class="project-card">
          <div class="project-img img-placeholder"></div>
          <div class="project-body">
            <h3>Project Three</h3>
            <p>Short description of this project and what it involved.</p>
          </div>
        </div>

        <div class="project-card coming-soon">
          More coming soon&hellip;
        </div>

      </div>
    </div>
  </main>

  <footer>
    <p>&copy; 2026 Galvanize Designs. All rights reserved.</p>
  </footer>

</body>
</html>
```

- [ ] **Step 2: Open in browser and verify**

```bash
open projects.html
```

Expected: 2-column grid of dark cards with gray image placeholders. 4th card has dashed border with "More coming soon…" text.

- [ ] **Step 3: Commit**

```bash
git add projects.html
git commit -m "feat: add projects gallery page"
```

---

## Task 6: contact.html — Contact Page

**Files:**
- Create: `contact.html`

- [ ] **Step 1: Create `contact.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Contact — Galvanize Designs</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@700;900&family=Inter:wght@400&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="css/style.css">
  <style>
    .contact-wrap {
      max-width: 480px;
      margin: 0 auto;
      text-align: center;
    }
    .contact-wrap h2 { margin-bottom: 1rem; }
    .contact-wrap .intro {
      color: var(--text-muted);
      margin-bottom: 2.5rem;
    }
    .contact-links {
      display: flex;
      flex-direction: column;
      gap: 1rem;
    }
    .contact-link {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 0.75rem;
      padding: 1rem;
      border: 1px solid var(--border);
      background: var(--bg-card);
      color: var(--text);
      font-size: 0.95rem;
      transition: border-color 0.2s, color 0.2s;
    }
    .contact-link:hover {
      border-color: var(--accent);
      color: var(--accent);
    }
    .contact-label {
      color: var(--text-muted);
      font-size: 0.75rem;
      text-transform: uppercase;
      letter-spacing: 1px;
      display: block;
      margin-bottom: 0.15rem;
    }
  </style>
</head>
<body>

  <nav>
    <a href="index.html" class="nav-brand">Galvanize Designs</a>
    <ul class="nav-links">
      <li><a href="about.html">About</a></li>
      <li><a href="skills.html">Skills</a></li>
      <li><a href="projects.html">Projects</a></li>
      <li><a href="contact.html" class="active">Contact</a></li>
    </ul>
  </nav>

  <main>
    <div class="container section">
      <div class="contact-wrap">
        <h2>Get In Touch</h2>
        <p class="intro">
          Lorem ipsum dolor sit amet, consectetur adipiscing elit.
          I'd love to hear about your project.
        </p>
        <div class="contact-links">
          <a href="mailto:hello@galvanize-designs.com" class="contact-link">
            <div>
              <span class="contact-label">Email</span>
              hello@galvanize-designs.com
            </div>
          </a>
          <a href="#" class="contact-link">
            <div>
              <span class="contact-label">LinkedIn</span>
              linkedin.com/in/yourhandle
            </div>
          </a>
          <a href="#" class="contact-link">
            <div>
              <span class="contact-label">Behance</span>
              behance.net/yourhandle
            </div>
          </a>
          <a href="#" class="contact-link">
            <div>
              <span class="contact-label">Instagram</span>
              @yourhandle
            </div>
          </a>
        </div>
      </div>
    </div>
  </main>

  <footer>
    <p>&copy; 2026 Galvanize Designs. All rights reserved.</p>
  </footer>

</body>
</html>
```

- [ ] **Step 2: Open in browser and verify**

```bash
open contact.html
```

Expected: Centered layout, 4 contact link blocks with label + value, hover turns border and text red. "Contact" nav link is red/bold.

- [ ] **Step 3: Commit**

```bash
git add contact.html
git commit -m "feat: add contact page"
```

---

## Task 7: Cross-Page Check & Final Push

- [ ] **Step 1: Open all pages and click through navigation**

```bash
open index.html
```

Click every nav link on every page. Verify:
- Active nav link is red/bold on each page
- Footer appears on all pages
- No broken links
- Pages look consistent (same nav, same fonts, same colors)

- [ ] **Step 2: Check mobile layout**

In your browser, open DevTools (F12 or Cmd+Opt+I) → toggle device toolbar → set width to 375px.

Verify:
- Nav stacks vertically
- Projects grid is 1 column
- Skills grid is 2 columns
- Text and buttons are readable

- [ ] **Step 3: Rename branch to main and push**

```bash
git branch -m master main
git push -u origin main
```

- [ ] **Step 4: Enable GitHub Pages**

1. Go to your repo on GitHub → Settings → Pages
2. Under "Source" select branch: `main`, folder: `/ (root)`
3. Click Save
4. Wait ~2 minutes, then visit: https://GradyHodge.github.io/Galvanize-Designs

- [ ] **Step 5: Verify live site**

Open https://GradyHodge.github.io/Galvanize-Designs in your browser.

Expected: Hero page loads with dark background, name, and CTA button. All nav links work. If blank, go to the repo's **Actions** tab for error details.
