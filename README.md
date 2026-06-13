# Sahara Sands — Business Website

A complete, production-ready static website for a sand supply business. Deployable on **GitHub Pages** for free.

## 🏗️ Project Structure

```
sand-business-website/
├── index.html              ← Main website page
├── assets/
│   ├── css/
│   │   ├── style.css       ← All layout, components, responsive styles
│   │   └── animations.css  ← Scroll reveal, hover effects, transitions
│   └── js/
│       └── main.js         ← Navbar, mobile menu, form, scroll effects
└── README.md
```

## 📄 Page Sections

| Section | Description |
|---|---|
| Navigation | Fixed header that shrinks on scroll, mobile hamburger menu |
| Hero | Full-screen with animated dune SVG, headline, stats |
| About | Company story, ISO badge |
| Products | 4 product cards (Construction, Silica, Mason, Landscaping sand) |
| Process | 4-step extraction → delivery flow |
| Why Us | 6-feature grid |
| Testimonials | 3 client quotes |
| Contact | Full enquiry form + contact details |
| Footer | Links, legal, GST info |

## 🚀 Deploy on GitHub Pages (Step-by-Step)

### Option A — Upload via GitHub Website

1. Go to [github.com](https://github.com) and log in.
2. Click **"New repository"** (the `+` button → New repository).
3. Name it `sand-business` (or anything you like).
4. Keep it **Public**.
5. Click **"Create repository"**.
6. Click **"uploading an existing file"** link on the next page.
7. Drag and drop **all files and folders** from this project.
8. Click **"Commit changes"**.
9. Go to **Settings → Pages**.
10. Under **Source**, select `main` branch and `/ (root)` folder.
11. Click **Save**.
12. Your site will be live at: `https://YOUR-USERNAME.github.io/sand-business/`

### Option B — Using Git Command Line

```bash
# 1. Inside your project folder
git init
git add .
git commit -m "Initial commit: Sahara Sands website"

# 2. Create repo on GitHub, then:
git remote add origin https://github.com/YOUR-USERNAME/sand-business.git
git branch -M main
git push -u origin main

# 3. Enable GitHub Pages in Settings → Pages
```

## ✏️ Customisation Guide

### Update Business Details

Open `index.html` and find & replace:

| Placeholder | Replace with |
|---|---|
| `Sahara Sands` | Your business name |
| `+91 98765 43210` | Your phone number |
| `orders@saharasands.in` | Your email address |
| `Faridabad, Haryana — 121001` | Your address |
| `GST: 06AAKCS1234M1Z5` | Your GST number |
| `Est. 2005` | Your founding year |

### Change Colors

Open `assets/css/style.css` and edit the `:root` variables at the top:

```css
:root {
  --sand-400: #c29a6c;  /* Accent / highlight color */
  --sand-800: #5e3f1a;  /* Primary button color */
  --dune-900: #1a1208;  /* Dark background color */
  --cream:    #faf6ef;  /* Page background */
}
```

### Connect the Contact Form

The form currently simulates submission. To make it actually send emails:

1. Go to [formspree.io](https://formspree.io) and create a free account.
2. Create a form and get your form endpoint URL.
3. In `index.html`, change:
   ```html
   <form class="contact-form" id="contact-form" novalidate>
   ```
   to:
   ```html
   <form class="contact-form" id="contact-form" action="https://formspree.io/f/YOUR_ID" method="POST">
   ```
4. Remove the JavaScript form handler in `main.js` (section 4).

## 🌐 Fonts

The site uses Google Fonts (loaded from CDN):
- **Playfair Display** — headings and display text
- **Inter** — body and UI text

These load automatically; no installation needed.

## 📱 Responsive

Fully responsive across:
- Desktop (1200px+)
- Tablet (768px–1024px)
- Mobile (< 768px)

## ✅ Features

- [x] Zero dependencies — pure HTML, CSS, JavaScript
- [x] Animated scroll reveal
- [x] Mobile navigation with hamburger menu
- [x] Animated SVG dune hero
- [x] Accessible keyboard navigation
- [x] Respects `prefers-reduced-motion`
- [x] Contact form with validation
- [x] SEO meta tags

---

Built for deployment on GitHub Pages. No build tools, no frameworks, no backend required.
