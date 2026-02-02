# Anelas Bread and Breakfast - Website Design

## Overview

A single-page website for "Anelas Bread and Breakfast", a Bed & Breakfast establishment. The site's primary goal is to encourage visitors to inquire about bookings via contact form, phone, email, or WhatsApp.

**Aesthetic:** Vintage, royal, old-world elegance - ornate frames, antique furniture vibes, aged textures.

---

## Color Palette

| Role | Color | Hex |
|------|-------|-----|
| Primary | Deep Burgundy | #722F37 |
| Secondary | Antique Gold | #C9A227 |
| Background | Aged Cream | #F5F0E6 |
| Text | Dark Charcoal | #2C2C2C |
| Accent | Dark Wood Brown | #3E2723 |

---

## Typography

- **Headings:** Playfair Display (elegant serif)
- **Body:** Lora (readable serif)
- **Accent:** Great Vibes (script for special touches)

---

## Page Structure

Single scrolling page with these sections:

### 1. Hero
- Full-viewport background image with dark overlay
- Centered: "Anelas Bread and Breakfast" in large serif
- Decorative flourish underneath
- Tagline placeholder
- Gold-bordered "Inquire Now" button
- Scroll indicator at bottom

### 2. Welcome/About
- Heading: "Welcome to Anelas" with flourishes
- Two-column layout (desktop):
  - Left: Framed vintage-style photo
  - Right: Story text (history, what makes it special)
- Stacks on mobile

### 3. Rooms
- Heading: "Our Rooms" with gold flourishes
- Grid of room cards (2-3 per row desktop, 1 mobile)
- Each card:
  - Framed photo (ornate gold border)
  - Room name
  - Brief description
  - Amenities icons
  - Optional price
  - "Inquire About This Room" link

### 4. Gallery
- Heading: "Gallery" with flourishes
- Masonry-style photo grid
- Ornate frame styling on each photo
- Click to open lightbox:
  - Dark backdrop
  - Large framed image
  - Previous/next navigation
  - Close button
  - Optional caption

### 5. Testimonials
- Heading: "Guest Stories"
- Elegant cards with:
  - Large gold quotation marks
  - Review text in italic
  - Guest name and date
- 3 cards on desktop, carousel on mobile

### 6. Location
- Heading: "Find Us"
- Two-column layout:
  - Left: Embedded Google Map
  - Right: Address, directions, nearby attractions
- Map on top for mobile

### 7. Contact
- Heading: "Get in Touch"
- Three columns (desktop):
  - **Form:** Name, Email, Phone, Message, Preferred dates
  - **Direct:** Phone, Email, Hours
  - **Social:** WhatsApp, Instagram, Facebook

### 8. Footer
- Dark burgundy background
- Three columns: Logo/tagline, Quick links, Contact summary
- Copyright line
- Gold decorative line at top

---

## Navigation

- Sticky header
- Logo/name on left
- Section links on right: About, Rooms, Gallery, Contact
- Hamburger menu on mobile
- Smooth scroll to sections

---

## Vintage Design Elements

- Ornate gold frames around photos (CSS)
- Decorative flourishes/dividers between sections
- Aged paper texture background
- Subtle drop shadows (like old paintings)
- Buttons styled as vintage labels
- Hand-drawn or engraved style icons
- Subtle vignette on hero image
- Optional sepia tint on photos

---

## Features

1. **Photo Lightbox** - Click images to view larger with navigation
2. **Embedded Google Map** - Shows location
3. **Guest Testimonials** - Carousel/cards for reviews
4. **Contact Form** - Via Formspree or Netlify Forms (free, no backend)
5. **Mobile Responsive** - All sections adapt to mobile

---

## Technical Stack

- **HTML5** - Semantic markup
- **CSS3** - Custom properties, flexbox, grid
- **JavaScript** - Vanilla JS for lightbox, mobile menu, smooth scroll
- **Hosting** - GitHub Pages or Netlify (free)
- **Form Handling** - Formspree or Netlify Forms

---

## File Structure

```
anelas-bnb/
├── index.html          # Main page
├── css/
│   └── styles.css      # All styling
├── js/
│   └── main.js         # Lightbox, menu, scroll
├── images/
│   └── [photos]        # All images
├── content.txt         # All placeholder text reference
└── README.md           # Update instructions
```

---

## Content Placeholders

All content sections will include clear placeholder markers for easy updating:

### Hero
- Background image
- Tagline

### About
- Photo of property/hosts
- Story text (history, philosophy, what's special)

### Rooms (repeat for each room)
- Photo
- Name
- Description (2-3 sentences)
- Sleeps count
- Amenities list
- Price per night

### Gallery
- 6-12 photos with captions

### Testimonials (3+)
- Quote text
- Guest name
- Date

### Location
- Full address
- Directions from major points
- Nearby attractions

### Contact
- Phone number
- Email address
- Hours/availability
- WhatsApp number
- Social media links

---

## Content File Template

A `content.txt` file will be provided listing all needed content:

```
=== HERO ===
Tagline: [e.g., "A timeless retreat in the heart of..."]

=== ABOUT ===
Story: [Your story here - 2-3 paragraphs about the history,
what guests can expect, your hospitality philosophy]

=== ROOM 1 ===
Name: [e.g., The Victoria Suite]
Description: [2-3 sentences]
Sleeps: [X]
Amenities: [King bed, Private bath, Garden view, WiFi, etc.]
Price: [From $XX/night]

=== ROOM 2 ===
[repeat structure]

=== TESTIMONIAL 1 ===
Quote: [Guest review]
Name: [Guest Name]
Date: [Month Year]

=== LOCATION ===
Address: [Full address]
Directions: [How to find you]
Nearby: [Attractions, restaurants, etc.]

=== CONTACT ===
Phone: [Number]
Email: [Address]
Hours: [When you're available]
WhatsApp: [Number]
Instagram: [URL]
Facebook: [URL]
```

---

## Next Steps

1. Create isolated workspace with git worktree
2. Write implementation plan
3. Build HTML structure
4. Add CSS styling with vintage theme
5. Implement JavaScript features
6. Create content.txt template
7. Write README with update instructions
8. Test on mobile and desktop
9. Deploy to hosting
