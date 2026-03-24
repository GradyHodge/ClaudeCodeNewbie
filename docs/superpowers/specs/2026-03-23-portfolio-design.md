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
- Dark background: `#111111`
- Card/component background: `#1e1e1e`
- Border color: `#333333`
- White body text: `#ffffff`
- Muted secondary text: `#aaaaaa`
- Red accent: `#ff4757`
- Hover state for links: `#ff6b78` (lighter red)
- High contrast, high impact

---

## Typography

- **Headings:** Montserrat (Google Fonts), weights 700 and 900
- **Body:** Inter (Google Fonts), weight 400
- **Scale:** `h1` 3rem, `h2` 2rem, `h3` 1.25rem, body 1rem, small/labels 0.85rem
- **Nav name:** Montserrat 900, all-caps, accent color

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
- Designer's name (large, bold, all-caps, Montserrat 900)
- Title/tagline beneath name (e.g. "Creative Designer")
- CTA button: "View My Work →" links to projects.html

### about.html — About Me
- Profile photo placeholder (images/profile.jpg), 200×200px circle crop
- Short bio paragraph (Lorem Ipsum placeholder text)
- Highlights: years of experience, design philosophy, interests

### skills.html — Skills & Tools
- 3-column grid of skill badge pills (pill shape, accent-colored border)
- Categories visually separated with a label: Design Tools, Soft Skills, Other
- Placeholder items: Figma, Photoshop, Illustrator, Canva, Typography, Color Theory, Communication, Collaboration

### projects.html — Work Gallery
- 2-column grid of project cards (card background `#1e1e1e`, border `#333`)
- Each card: image placeholder (400×300px ratio), project title, 1-line description
- 3 placeholder cards + 1 "Coming Soon" card (dashed border, muted)
- Cards are not linked in v1; linking added when real project pages exist

### contact.html — Contact
- Short intro line (Lorem Ipsum placeholder)
- Email link (placeholder: hello@galvanize-designs.com)
- Social links: LinkedIn, Behance, Instagram (# placeholder hrefs)
- Simple centered layout — no contact form

---

## Shared Components

### Navigation (`css/style.css`)
- Fixed top nav bar, background `#111`, subtle bottom border `#333`
- Left: designer name in accent color (Montserrat 900, all-caps)
- Right: page links in `#aaaaaa`; active page link in `#ff4757` bold
- Active state: each page manually adds `class="active"` to its own nav link

### Footer
- Minimal — copyright line only, centered
- Same dark background as nav, muted text

### Responsive Layout
- Mobile-first CSS using a single breakpoint at 768px
- Navigation: collapses to stacked vertical links below 768px
- Projects grid: 2 columns on desktop, 1 column on mobile
- Skills grid: 3 columns on desktop, 2 columns on mobile

---

## Placeholder Content

All text and images use Lorem Ipsum / placeholder values. The site is a ready-to-fill template. Images use a gray `#333` div as placeholder until real images are added.

---

## Accessibility

- All images have `alt` attributes
- Semantic HTML (`<nav>`, `<main>`, `<footer>`, `<section>`)
- Color contrast: white on `#111` passes WCAG AA

---

## Deployment

1. Push to `main` branch of `GradyHodge/Galvanize-Designs`
2. Enable GitHub Pages: Settings → Pages → branch: `main`, folder: `/ (root)`
3. Site live within ~2 minutes at `https://GradyHodge.github.io/Galvanize-Designs`
4. Verify by visiting the URL; if blank, check the Actions tab for build errors

---

## Out of Scope

- Contact form (no backend)
- Individual project detail pages (added later when content exists; future cards will link to `project-[name].html`)
- Blog or writing section
- JavaScript interactions or animations
