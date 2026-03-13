# Multi-Page Layout

A clean, responsive multi-page website built with pure HTML, CSS, and JavaScript. All four pages share the same navigation, footer, styles, and JavaScript, making it easy to keep the whole site consistent. No frameworks, no dependencies, no internet connection required.



## Live Preview

Open `index.html` in any browser. No server or build step needed.

To navigate between pages, use the links in the navbar — they work as normal HTML file links.

---

## File structure

```
multi-page-layout/
├── index.html        ← Home page
├── about.html        ← About page
├── services.html     ← Services page
├── contact.html      ← Contact page with a working form
├── shared.css        ← All styles — linked by every page
└── shared.js         ← All JavaScript — linked by every page
```

---

## Pages

| File | What it contains |
|------|-----------------|
| `index.html` | Hero section — full-screen welcome with headline and buttons |
| `about.html` | Two-column layout (text + image) and a three-column values grid |
| `services.html` | Three-column card grid — one card per service |
| `contact.html` | Contact details on the left, validated contact form on the right |

---

## Features

- **Shared navigation** — the same navbar appears on every page; the active link is highlighted automatically based on the current filename
- **Shared footer** — consistent footer across all pages
- **Mobile hamburger menu** — nav links collapse on small screens with an animated open/close button
- **Navbar shadow on scroll** — a subtle shadow appears when the user scrolls down
- **Contact form validation** — the form checks all fields before submitting and shows inline error messages
- **Fully responsive** — works on desktop, tablet, and mobile
- **Offline ready** — uses system fonts, no Google Fonts or CDN links

---

## How it works

### Shared styles (`shared.css`)
Every page links to the same CSS file in its `<head>`:

```html
<link rel="stylesheet" href="shared.css" />
```

This means you only need to change a color or font in one place and it updates across all four pages.

### Shared JavaScript (`shared.js`)
Every page loads the same JS file before `</body>`:

```html
<script src="shared.js"></script>
```

It handles three things:
1. Navbar shadow when the page is scrolled
2. Hamburger menu open and close
3. Marking the correct nav link as active based on the current page filename

### Page-specific styles
If a page needs extra styles (e.g. the hero section on the home page, or the contact form layout), they are added in a `<style>` tag inside that page's `<head>`, below the shared CSS link.

---

## How to customise

### Change the colors or font
Open `shared.css` and edit the `:root` block at the very top:

```css
:root {
  --color-bg:        #f9f8f5;   /* page background */
  --color-white:     #ffffff;   /* card and nav background */
  --color-border:    #e5e2db;   /* lines and outlines */
  --color-text:      #1a1917;   /* main text */
  --color-text-soft: #7a776f;   /* secondary text */
  --color-accent:    #0f5132;   /* buttons and highlights */
}
```

One change here updates every page at once.

### Change the site name
Search for `Studio` across all HTML files and replace it with your real name or brand.

### Add a new page
1. Copy any existing page (e.g. `about.html`) and rename it
2. Add a link to it in the navbar inside every page
3. Do the same in `shared.js` — no extra code is needed; the active link logic works automatically based on the filename

### Add a real image
Find the placeholder div on `about.html`:

```html
<div class="image-placeholder">Your photo here</div>
```

Replace it with:

```html
<img src="your-photo.jpg" alt="Description" />
```

### Make the contact form actually send emails
The form currently only validates and shows a success message. To make it send a real email, replace the form's `submit` handler in `contact.html` with a `fetch()` call to a backend endpoint or a service like [Formspree](https://formspree.io) or [EmailJS](https://www.emailjs.com).

---

## Browser support

Works in all modern browsers: Chrome, Firefox, Safari, Edge.
No JavaScript frameworks 



