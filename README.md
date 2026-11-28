# Church Website Template (Premium & Reusable)

A clean, scalable, and backend-ready church website template built with **HTML, CSS, and JavaScript**.  
Designed to be reusable across multiple organizations with minimal modification.

This version is currently deployed for **Methodist Church Ijoku, Sagamu Circuit** and structured for future CMS or backend integration (Firebase / Django / API-based).

---

## 🚀 Features

- Clean & premium UI (traditional + modern blend)
- Fully responsive layout (mobile-ready)
- Modular CSS architecture
- Backend-ready HTML structure
- Sermons (audio & video ready)
- Gallery & Contact pages
- Easy to customize for other clients

---

## 🎨 Styling Philosophy

- `main.css` → global styles (colors, typography, header, footer)
- Page-specific CSS files → layout & spacing only

This ensures:

- No style conflicts
- Easy reuse across projects
- Safe future scaling

---

## Content management, login and live streaming

The old `admin/` pages in this repo were visual mock-ups only: they had no authentication and saved nothing, so they have been removed to avoid giving a false sense of a protected area.

The full CMS is available in the maintained template kit, **[danieldave/church-website](https://github.com/danieldave/church-website)**: real member login (email + password and magic link), announcement posting with pinning and expiry, YouTube/Facebook/audio live streaming, sermons, events with RSVP, prayer requests and testimony moderation, all protected by Supabase Row Level Security. A ready-made configuration for this church is included there as `examples/methodist-ijoku.config.js`, so moving across is a matter of copying that file to `church.config.js` and deploying.

---

## 🛠️ Local Development

### Run Local Server (Recommended)

Using Python:

```bash
python -m http.server 5500
```
