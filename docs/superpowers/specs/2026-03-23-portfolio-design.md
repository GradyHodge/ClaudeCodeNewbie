# Galvanize-Designs Portfolio — Design Spec
**Date:** 2026-03-23
**Repo:** https://github.com/GradyHodge/Galvanize-Designs
**Deployed at:** https://GradyHodge.github.io/Galvanize-Designs

---

## Overview

A personal portfolio website for a designer, hosted on GitHub Pages. Goals: attract employers, showcase projects, and establish an online presence. Built with plain HTML/CSS across multiple pages — no build tools, no frameworks.

---

## Visual Style

**Bold & Modern**
- Dark background (`#111`)
- White body text
- Red accent color (`#ff4757`)
- Strong, heavy typography
- High contrast, high impact

---

## Site Structure

```
Galvanize-Designs/
├── index.html        ← Hero / home
├── about.html        ← About me
├── skills.html       ← Skills & tools
├── projects.html     ← Work gallery
├── contact.html      ← Email & social links
├── css/
│   └── style.css     ← Shared styles (dark theme, nav, components)
└── images/           ← Profile photo, project screenshots
```

---

## Pages

### index.html — Hero
- Full-viewport dark hero section
- Designer's name (large, bold, all-caps)
- Title/tagline beneath name (e.g. "Creative Designer")
- CTA button: "View My Work →" links to projects.html

### about.html — About Me
- Profile photo placeholder (images/profile.jpg)
- Short bio paragraph (placeholder text)
- Highlights: years of experience, design philosophy, interests

### skills.html — Skills & Tools
- Grid of skill tags / tool names
- Categories: Design Tools, Soft Skills, Other
- Placeholder items (Figma, Photoshop, Illustrator, etc.)

### projects.html — Work Gallery
- 2-column grid of project cards
- Each card: image placeholder, project title, short description
- 3 placeholder cards + 1 "Coming Soon" card
- Cards link to detail pages (future work)

### contact.html — Contact
- Short intro line
- Email link (placeholder)
- Social links: LinkedIn, Behance, Instagram (placeholder)
- Simple, clean layout — no contact form

---

## Shared Components

### Navigation (`css/style.css`)
- Fixed top nav bar, dark background
- Left: designer name in accent color
- Right: page links (About, Skills, Projects, Contact)
- Active page link highlighted in accent color

### Footer
- Minimal — copyright line only
- Same dark background as nav

---

## Deployment

1. Push to `main` branch of `GradyHodge/Galvanize-Designs`
2. Enable GitHub Pages: Settings → Pages → branch: `main`, folder: `/ (root)`
3. Site live at `https://GradyHodge.github.io/Galvanize-Designs`

---

## Out of Scope

- Contact form (no backend)
- Individual project detail pages (added later when content exists)
- Blog or writing section
- Animations or JavaScript interactions
- Mobile responsiveness (future enhancement)
