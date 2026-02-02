# Anelas Bread and Breakfast Website

A vintage-styled, single-page website for Anelas Bread and Breakfast.

## Quick Start

1. Open `index.html` in a browser to preview
2. Fill in `content.txt` with your information
3. Update `index.html` with your content
4. Add images to the `/images` folder
5. Deploy to free hosting

## File Structure

```
anelas-bnb/
├── index.html      # Main page - edit text here
├── css/
│   └── styles.css  # Styling (edit colors/fonts here)
├── js/
│   └── main.js     # Lightbox, menu, animations
├── images/         # Your photos go here
├── content.txt     # Content template to fill in
└── README.md       # This file
```

## How to Update Content

### Option 1: Edit HTML Directly
1. Open `index.html` in a text editor
2. Find text marked with `[REPLACE: ...]`
3. Replace with your actual content
4. Save and refresh browser to see changes

### Option 2: Give Content to Claude
1. Fill in `content.txt` completely
2. Share the file with Claude
3. Ask: "Update the website with this content"

## Adding Images

1. Place images in the `/images` folder
2. Use these exact filenames:
   - `hero.jpg` - Hero background
   - `about.jpg` - About section
   - `room-1.jpg`, `room-2.jpg`, `room-3.jpg` - Rooms
   - `gallery-1.jpg` through `gallery-8.jpg` - Gallery
3. Update `index.html` to reference them:

**Before (placeholder):**
```html
<div class="placeholder-image">
    <span>Room 1 Photo</span>
</div>
```

**After (real image):**
```html
<img src="images/room-1.jpg" alt="The Victoria Suite">
```

## Setting Up Contact Form

1. Go to [Formspree](https://formspree.io) (free)
2. Sign up and create a new form
3. Copy your Form ID (looks like `xyzabcde`)
4. In `index.html`, find:
   ```html
   action="https://formspree.io/f/[YOUR_FORM_ID]"
   ```
5. Replace `[YOUR_FORM_ID]` with your actual ID

## Adding Google Map

1. Go to [Google Maps](https://maps.google.com)
2. Search for your address
3. Click "Share" → "Embed a map"
4. Copy the `src` URL from the embed code
5. In `index.html`, replace the placeholder map URL

## Customizing Colors

Edit the `:root` section in `css/styles.css`:

```css
:root {
    --color-primary: #722F37;      /* Burgundy - buttons, headings */
    --color-secondary: #C9A227;    /* Gold - accents, borders */
    --color-background: #F5F0E6;   /* Cream - page background */
    --color-text: #2C2C2C;         /* Dark - body text */
}
```

## Adding/Removing Rooms

### To add a room:
1. Copy a `<article class="room-card">...</article>` block
2. Paste it within the `.rooms__grid` div
3. Update the content and image

### To remove a room:
1. Delete the entire `<article class="room-card">...</article>` block

## Free Hosting Options

### GitHub Pages (Recommended)
1. Create a GitHub account
2. Create a new repository
3. Upload all files
4. Go to Settings → Pages → Enable
5. Your site will be at `username.github.io/repo-name`

### Netlify
1. Go to [Netlify](https://netlify.com)
2. Drag and drop your folder
3. Get a free URL instantly

### Vercel
1. Go to [Vercel](https://vercel.com)
2. Import from GitHub or upload
3. Automatic deployments

## Browser Support

Works in all modern browsers:
- Chrome, Firefox, Safari, Edge
- Mobile browsers (iOS Safari, Chrome for Android)

## Need Help?

Common issues:

**Images not showing:**
- Check filename matches exactly (case-sensitive)
- Ensure images are in `/images` folder

**Form not working:**
- Verify Formspree ID is correct
- Check you're viewing via a server (not `file://`)

**Styling looks wrong:**
- Clear browser cache (Ctrl+Shift+R)
- Check for typos in CSS edits
