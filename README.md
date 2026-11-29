# 🍽️ Royal Taste Restaurant — Menu Website

A single-page restaurant menu website: dark theme, sticky navigation, live dish search, and a working contact form.

🌐 **Live demo:** https://ahmadlashari55.github.io/restaurant-menu-website/

## ✨ Features

- **16 dishes in 4 categories** — Starters, Main Course, Desserts, Drinks, with real photos and prices in Rs
- **Live search** — matches dish names and descriptions; empty categories hide automatically, with a "No dishes found" message
- **Working contact form** — messages are sent via FormSubmit to ahmadrazalashari5@gmail.com
- **Responsive design** — card grid adapts to any screen; the 3D card tilt is disabled on touch/small screens
- **Fast loading** — dish photos are lazy-loaded, with an inline fallback image if a photo ever fails

## 🖼️ Images

Photos are hotlinked from **Wikimedia Commons** (freely licensed). Every image URL in `index.html` was verified to return HTTP 200 with an image content-type before publishing. If a photo ever goes offline, an `onerror` fallback swaps in a small inline "Royal Taste" placeholder, and the dark card background means no broken white box ever shows.

## ✉️ Contact form

The form posts to FormSubmit (`https://formsubmit.co/ahmadrazalashari5@gmail.com`). **First message:** the owner must click the activation email FormSubmit sends before messages start arriving. After sending, visitors are returned to the live site.

## 🛠️ Tech

- HTML + CSS + vanilla JavaScript — no frameworks, no build step
- Poppins font (Google Fonts)
- Tidio live-chat widget (owner's own widget)

## 🚀 Run it locally

Just open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server
```

Then open http://localhost:8000
