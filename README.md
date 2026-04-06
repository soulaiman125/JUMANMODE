<picture>
  <source media="(prefers-color-scheme: dark)" srcset="src/assets/logos/ChatGPT Image 21 مارس 2026، 03_27_33 م.png" />
  <img alt="JUMANMODE Logo" src="src/assets/logos/ChatGPT Image 21 مارس 2026، 03_27_33 م.png" height="80" />
</picture>

# JUMANMODE — Handcrafted Luxury Bags

A modern, elegant, and production-ready e-commerce storefront built with React, Vite, TailwindCSS, and Framer Motion. Showcasing handcrafted beaded and crystal bags from Morocco.

---

## ✨ Features

- 🛍 **Full e-commerce flow** – Browse, filter, quick-view, add to cart, checkout
- 🛒 **Persistent cart** – Cart items persist across browser sessions via `localStorage`
- 🎨 **Premium UI/UX** – Luxury editorial design with smooth Framer Motion animations
- 📱 **Fully responsive** – Mobile-first layout with animated mobile navigation
- ♿ **Accessible** – ARIA roles, labels, focus management, keyboard navigation, live regions
- ⚡ **Performance** – Route-based code splitting with `React.lazy` + `Suspense`
- 🛡 **Error Boundary** – Global fallback UI for uncaught render errors
- 🔢 **Design tokens** – CSS custom properties sync with Tailwind color/font tokens

---

## 🧑‍💻 Tech Stack

| Tool | Version | Purpose |
|------|---------|---------|
| [React](https://react.dev) | ^18.3 | UI framework |
| [Vite](https://vitejs.dev) | ^5.4 | Build tool & dev server |
| [TailwindCSS](https://tailwindcss.com) | ^3.4 | Utility-first styling |
| [Framer Motion](https://www.framer.com/motion/) | ^11 | Animations & transitions |
| [React Router DOM](https://reactrouter.com) | ^6.30 | Client-side routing |

---

## 📁 Project Structure

```
src/
├── assets/
│   ├── images/          # Product and gallery images
│   └── logos/           # Brand logo
├── components/          # Reusable UI components
│   ├── CartDrawer.jsx   # Slide-in cart panel
│   ├── ErrorBoundary.jsx# Global render error fallback
│   ├── FeaturedCarousel.jsx
│   ├── FilterBar.jsx
│   ├── Footer.jsx
│   ├── LuxuryLoader.jsx # Initial page loader
│   ├── Navbar.jsx       # Sticky, transparent-on-hero nav
│   ├── PageTransition.jsx
│   ├── ProductCard.jsx
│   ├── QuickViewModal.jsx
│   ├── QuantitySelector.jsx
│   ├── SectionTitle.jsx
│   ├── SocialConnectSection.jsx
│   └── SocialIcons.jsx
├── constants/
│   └── navigation.js    # Nav links, brand name constants
├── context/
│   └── CartContext.jsx  # useReducer cart + localStorage
├── data/
│   └── products.js      # Product catalogue
├── hooks/
│   └── useScrolled.js   # Reusable scroll detection hook
├── pages/               # Route-level page components (lazy-loaded)
│   ├── AboutPage.jsx
│   ├── CartPage.jsx
│   ├── CheckoutPage.jsx
│   ├── ContactPage.jsx
│   ├── HomePage.jsx
│   ├── NotFoundPage.jsx
│   ├── ProductDetailsPage.jsx
│   └── ShopPage.jsx
├── utils/
│   └── currency.js       # Intl.NumberFormat price formatter
├── App.jsx              # Routes + lazy loading + Suspense
├── index.css            # Design tokens, base styles, components
└── main.jsx             # Entry point + providers
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js ≥ 18
- npm ≥ 9

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/your-username/jumanmode.git
cd jumanmode

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 📜 Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Build production bundle to `dist/` |
| `npm run preview` | Preview the production build locally |

---

## 🌐 Pages & Routes

| Route | Page |
|-------|------|
| `/` | Home — Hero, Featured Products, Gallery |
| `/shop` | Shop — All Products with filters |
| `/products/:id` | Product Detail — Images, details, add to cart |
| `/cart` | Cart — Manage items and proceed |
| `/checkout` | Checkout — Multi-step form (Shipping → Payment → Confirm) |
| `/about` | About — Brand story and values |
| `/contact` | Contact — Form + social shortcuts |

---

## 🎨 Design System

All design tokens are defined in two places that stay in sync:

- **`tailwind.config.js`** – Extends colors (`cream`, `sand`, `gold`, `cocoa`), fonts (`heading`, `body`), shadows, animations
- **`src/index.css`** – CSS custom properties (`--color-cream`, `--color-gold`, etc.) + component utilities (`.btn-primary`, `.btn-outline`, `.card-base`, `.input-field`)

---

## ♿ Accessibility

- All interactive elements have descriptive `aria-label` attributes
- Modal dialogs use `role="dialog"` and `aria-modal="true"`
- Carousel uses `role="tablist"` with `aria-selected` indicators
- Quantity stepper uses `<output>` with `aria-live="polite"`
- Focus styles use `focus-visible` (keyboard-only, not mouse)
- Global `::selection` and `:focus-visible` styles defined

---

## 🚢 Deployment

### Vercel (Recommended)

```bash
npm run build
# Push to GitHub, then import into Vercel
```

### Netlify

```bash
npm run build
# Deploy the dist/ folder or connect your GitHub repo
```

### Manual / Static

```bash
npm run build
# Serve the dist/ folder with any static host
```

> **Note:** Since this uses client-side routing, ensure your host redirects all requests to `index.html` (e.g., Netlify's `_redirects` file with `/* /index.html 200`).

---

## 📄 License

MIT License. See [LICENSE](LICENSE) for details.
update

---

<p align="center">Made with ❤️ and crystal beads by JUMANMODE</p>
