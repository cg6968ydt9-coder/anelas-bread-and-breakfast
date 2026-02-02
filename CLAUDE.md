# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Anelas Bread and Breakfast - a single-page vintage-styled website for a Bed & Breakfast. Static HTML/CSS/JS with no build tools or framework.

## Quick Reference

**Preview:** Open `index.html` in browser (no server needed for basic preview)

**Test with local server:**
```bash
python3 -m http.server 8000
# Then visit http://localhost:8000
```

## Architecture

### File Structure
- `index.html` - Single page with all sections (Hero, About, Rooms, Gallery, Testimonials, Location, Contact, Footer)
- `css/styles.css` - All styling using CSS custom properties for theming
- `js/main.js` - Vanilla JS: lightbox, mobile menu, smooth scroll, scroll animations
- `content.txt` - Template listing all content placeholders for owner to fill
- `images/` - Photo assets

### Design System

CSS variables in `:root` control the vintage royal theme:
```css
--color-primary: #722F37     /* Burgundy */
--color-secondary: #C9A227   /* Gold */
--color-background: #F5F0E6  /* Aged cream */
```

Fonts: Playfair Display (headings), Lora (body), Great Vibes (accents)

### Content Placeholders

Text marked `[REPLACE: ...]` in HTML indicates content the owner needs to provide. The `content.txt` file mirrors all placeholders.

### Image Handling

- Placeholder divs with class `placeholder-image` show where images go
- Real images use class `dreamy-image` for vintage filter effect (sepia, soft glow, vignette)
- Expected filenames: `hero.jpg`, `about.jpg`, `room-1.jpg`, `gallery-1.jpg` through `gallery-8.jpg`

### Contact Form

Uses Formspree - owner replaces `[YOUR_FORM_ID]` in form action URL.
