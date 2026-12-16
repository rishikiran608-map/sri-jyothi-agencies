# Sri Jyothi Agencies — B2B Wholesale FMCG Digital Catalogue

A responsive, zero-dependency B2B wholesale product catalogue and WhatsApp order enquiry web application built for **Sri Jyothi Agencies** (Yerraguntla, Andhra Pradesh), an authorized distributor for 16+ FMCG brands serving retail stores and supermarkets.

**Live Demo:** [sri-jyothi-agencies.vercel.app](https://sri-jyothi-agencies.vercel.app/)

---

## Key Features

- **265+ Products Across 16 Brands & 5 Categories** — Structured JSON-backed catalogue (`js/products-v2.js`) covering Food & Spices, Home Care & Detergents, Incense & Agarbatti, Personal Care & Soaps, and Snacks & Confectionery.
- **Pack-Size Variant Grouping** — Automatically groups SKUs by base product name with interactive size selector pills on each card.
- **Instant Search & Multi-Axis Filtering** — Real-time search synced across desktop and mobile, plus category sidebar/pills, horizontal brand filters, and a **Saved / Favorites** list persisted in `localStorage`.
- **Bulk Order Mode** — Toggleable table/input mode allowing retailers to enter case quantities across multiple products and add them to the enquiry cart in one click.
- **WhatsApp Order Enquiry Checkout** — Slide-over cart drawer with `localStorage` persistence, abandoned-cart recovery banner, and formatted WhatsApp deep-link (`wa.me`) order generation with automatic case-to-piece calculations.
- **Bilingual Support (English / Telugu)** — Instant `తె / EN` language toggle for local kirana store owners.
- **Dark Mode & Responsive UI** — CSS custom-property theming, scroll-reveal animations via `IntersectionObserver`, animated stats counter, product quick-view modal, and CSS-only certificate lightboxes.

---

## Tech Stack

- **Frontend:** HTML5, CSS3 (Grid/Flexbox, CSS Variables, Responsive Media Queries), Vanilla JavaScript (ES6+)
- **State & Persistence:** Browser `localStorage` (enquiry cart, favorites, theme preference)
- **Hosting & Caching:** Vercel (`vercel.json` cache-control headers)

---

## Project Structure

```text
├── index.html          # Main application layout, modals, and SEO/OG meta tags
├── vercel.json         # Static hosting cache-control configuration
├── css/
│   └── styles-v2.css   # Design system, light/dark themes, animations, responsive rules
├── js/
│   ├── products-v2.js  # Product catalogue data (CATEGORIES, BRANDS, PRODUCTS_DATA)
│   └── app-v2.js       # Filtering, variant grouping, cart, bulk mode, i18n, WhatsApp checkout
└── images/
    ├── certificates/   # Distributor authorization & GST certificates
    ├── products/       # Product pack shots
    └── shop/           # Storefront & warehouse photos
```

---

## Running Locally

Since this is a static web application with no build step required, you can serve it with any local HTTP server:

```bash
# Using Python
python -m http.server 8000

# Or using Node.js
npx serve .
```

Then open `http://localhost:8000` in your browser.
