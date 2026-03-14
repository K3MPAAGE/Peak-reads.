# 📖 PEAKreads

**Your Reading Universe** — Manga, Manhwa, Novels, eBooks & Classics, all in one place.

![PEAKreads](./icon-192.png)

## Features

- 🥭 **Manga & Manhwa** — Live from MangaDex (40M+ titles)
- 📚 **Books & Novels** — Powered by Open Library
- 🏛️ **Classics** — Internet Archive gems
- ❤️ **Favourites** — Save titles to your list
- 👤 **Profile & History** — Track what you've read
- 📱 **PWA** — Install on any device, works offline
- 🌙 **Dark UI** — Built for comfortable reading

## Tech Stack

- Vanilla HTML / CSS / JS — zero dependencies
- PWA with Service Worker (offline support)
- MangaDex API, Open Library API, Internet Archive API

---

## 🚀 Deploy

### Vercel (recommended)
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)

1. Fork this repo
2. Go to [vercel.com](https://vercel.com) → **Add New Project** → import your fork
3. Click **Deploy** — no build settings needed

### Netlify
1. Fork this repo
2. Go to [netlify.com](https://netlify.com) → **Add new site** → **Import from Git**
3. Select your fork → click **Deploy** (rename `vercel.json` or add a `netlify.toml`)

### GitHub Pages
1. Fork this repo
2. Go to **Settings → Pages**
3. Set source to **main branch / root**
4. Your app will be live at `https://yourusername.github.io/peakreads`

---

## 📱 Install as Mobile App

Once deployed, open the URL on your phone:
- **Android (Chrome)** → tap the menu → "Add to Home Screen"
- **iOS (Safari)** → tap Share → "Add to Home Screen"

The app launches fullscreen with the PEAKreads icon — no browser UI.

---

## Project Structure

```
peakreads/
├── index.html          # Full app (single file)
├── manifest.json       # PWA manifest
├── sw.js               # Service worker (offline + caching)
├── vercel.json         # Vercel deploy config
├── favicon.ico         # Browser tab icon
├── icon-16.png         # Favicon
├── icon-32.png         # Favicon
├── icon-180.png        # Apple touch icon
├── icon-192.png        # PWA icon
├── icon-512.png        # PWA icon (large)
└── icon-512-maskable.png  # Android adaptive icon
```

---

Made with ❤️ by **K³M**
