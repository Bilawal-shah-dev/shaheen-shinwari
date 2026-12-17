# 🍖 Shaheen Shinwari — Restaurant Website

A frontend-only ordering website for **Shaheen Shinwari Bar.B.Q & Family Restaurant**
(Rashid Minhas Road, Gulshan-e-Jamal, Karachi). Customers browse the full menu, build a cart
and send the order straight to the restaurant on **WhatsApp**. No backend, no database, no payments.

🌐 **Live site:** https://bilawal-shah-dev.github.io/shaheen-shinwari/

<!-- Add a screenshot later:  ![Preview](images/preview.jpg) -->

## ✨ Features

- 🎬 Cinematic, scroll-driven hero with video scenes
- 📋 Full menu (75 dishes, 8 categories) with sizes (Half / 1 kg…), add-ons, search, sort and Mutton / Chicken / Beef filters
- 🛒 Cart saved on the device, floating cart bar on mobile, split-the-bill
- 🚚 Checkout for **Delivery, Pickup and Dine-in**, each with its own WhatsApp number and its own details
- ↻ "Order again" and saved customer details (stored only in the visitor's browser)
- 📱 Table QR links (`?type=dinein&table=5`) and dish share links
- 🟢 Open / Closed badge and an announcement bar
- 📅 Table booking and party / bulk enquiry forms → WhatsApp
- 🍽 "What should I eat?" combo suggestions based on group size and budget
- 🌐 English / اردو toggle for menu and checkout
- 🖨 Printable menu, FAQ, SEO structured data, installable PWA
- 📊 Menu can come from the code **or** a published Google Sheet

## 🧰 Tech

HTML · CSS · vanilla JavaScript in a single `index.html`, no frameworks and no build step.
`manifest.webmanifest` + `sw.js` make it installable and cache the images.

## 📁 Structure

| File | What it does |
|---|---|
| `index.html` | The whole website |
| `manifest.webmanifest` | PWA install settings |
| `sw.js` | Service worker (offline cache) |
| `images/` | Photos, icons and the share image |

## ✏️ Customising

Everything editable is at the top of the `<script>` in `index.html`:

- `CONFIG` — name, phones, WhatsApp numbers, address, timings, social links, announcement
- `CODE_MENU` — one line per dish. Change a number to change a price.
- `menuSource: "code" | "sheet"` — menu from the file, or from a Google Sheet (`sheetCsvUrl`)
- `UR` — Urdu dish names · `FAQ_EXTRA` — extra FAQ · `REVIEWS` — approved reviews

## 🖥️ Run locally

```bash
python -m http.server 8000
# open http://localhost:8000
```
(The service worker and install prompt only work on `localhost` or HTTPS, not by double-clicking the file.)

## 🚀 Deploy

Push to GitHub and enable **Settings → Pages → Deploy from a branch → main / root**.

## 🔗 Handy URL parameters

| URL | Result |
|---|---|
| `?type=dinein&table=5` | Checkout opens as Dine-in, table 5 |
| `?type=pickup` / `?type=delivery` | Checkout starts with that order type |
| `?dish=chicken-karahi` | Opens that dish |

## 📝 Notes

Menu, name and branding belong to Shaheen Shinwari. Website code by
[Syed Muhammad Bilawal Ali](https://github.com/Bilawal-shah-dev).
Prices in the menu should always be confirmed with the restaurant.