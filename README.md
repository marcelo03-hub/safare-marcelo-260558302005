# SAFARÉ — Muslim Journey & Travel

> **Beyond the Journey, Closer to Allah**

SAFARÉ is a modern, editorial web platform for premium Umrah pilgrimages, Islamic heritage tours, and Muslim-friendly international travel across **Saudi Arabia** (Makkah, Madinah, Thaif, AlUla) and **Turkey** (Istanbul, Cappadocia).

---

## ✨ Features

- **Atmospheric Hero & Journey Search Bar**
  - Scroll-linked parallax hero framed inside a warm cream editorial layout.
  - Floating search bar to filter journeys by destination, preferred travel month, and traveler count, with smooth scroll and active search summary feedback.
- **Curated Destinations Explorer**
  - Six featured destinations across **Saudi Arabia** (*Makkah, Madinah, Thaif, AlUla*) and **Turkey** (*Istanbul, Cappadocia*).
  - Region filter tabs (`All`, `Saudi Arabia`, `Turkey`), spotlight navigation arrows, editorial index, and rich destination detail modals with featured stops, best season, and ideal duration.
- **Three-Tier Umrah Packages**
  - **Essential Umrah** (9 Days · 8 Nights) — 4-star sanctuary hotels and Haramain High-Speed Rail.
  - **Premium Umrah** (12 Days · 11 Nights) — 5-star direct courtyard suites with Thaif or AlUla heritage excursion.
  - **Luxury Umrah** (14 Days · 13 Nights) — Bespoke private pilgrimage with Kaaba/Haram-view suites and AlUla or Istanbul extensions.
- **Three Pillars of Experience**
  - *01. Spiritual Journey* — Meaningful, prayer-centered pilgrimage guidance.
  - *02. Cultural Discovery* — Historian-led Islamic & Ottoman heritage exploration.
  - *03. Extraordinary Escape* — Scenic halal-friendly retreats across valleys, mountains, and desert sanctuaries.
- **Interactive Consultation & Member Modals**
  - Accessible dialogs (`DestinationModal`, `PackageModal`, `AuthModal`) with client-side form validation for bespoke pricing inquiries, custom itineraries, and SAFARÉ Member Circle sign-in/registration.
- **Testimonials, Brand Story & Newsletter**
  - Expandable *About SAFARÉ* commitments drawer, traveler stories, partner trust strip, and validated newsletter subscription.
- **Accessible & Motion-Aware UI**
  - Built with `MotionConfig reducedMotion="user"` and CSS `prefers-reduced-motion` support.

---

## 🛠️ Tech Stack

| Category | Technology |
| --- | --- |
| **Framework** | [React 19](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/) |
| **Build Tool** | [Vite 8](https://vite.dev/) |
| **Styling** | [Tailwind CSS v4](https://tailwindcss.com/) (`@tailwindcss/vite`) |
| **Animations** | [Motion](https://motion.dev/) (`motion/react`) |
| **Icons** | [Lucide React](https://lucide.dev/) |
| **Typography** | `Plus Jakarta Sans` (display) & `Manrope` (body) |
| **Testing** | Node.js Test Runner (`node:test`) + `tsx` |

### Design Palette

| Token | Hex | Usage |
| --- | --- | --- |
| Deep Emerald | `#123D35` | Primary backdrop, headings, primary buttons |
| Forest Green | `#1D5145` | Secondary accents & hover states |
| Warm Cream | `#F6F1E8` | Editorial sheet & modal surfaces |
| Warm Sand | `#D8C7A5` | Subtle borders, dividers, muted highlights |
| Heritage Gold | `#B99A63` | Accent markers, CTAs, icons |
| Charcoal | `#242824` | Body typography |

---

## 📁 Project Structure

```text
safare/
├── public/
│   └── assets/aistudio/          # Reference visual assets
├── src/
│   ├── assets/images/            # Destination, hero, experience & suite photography
│   ├── components/
│   │   ├── AboutSection.tsx      # Brand philosophy & expandable commitments
│   │   ├── DestinationsSection.tsx # Region filters, spotlight & destination cards
│   │   ├── ExperienceSection.tsx # 3 core journey pillars
│   │   ├── Footer.tsx            # Brand emblem, links, destinations & contact info
│   │   ├── HeroSection.tsx       # Parallax hero & floating search bar
│   │   ├── Modals.tsx            # Destination, Package Inquiry & Auth dialogs
│   │   ├── Navbar.tsx            # Sticky header with responsive mobile drawer
│   │   ├── NewsletterSection.tsx # Validated email journal signup
│   │   ├── PartnerStrip.tsx      # Trust & service highlights strip
│   │   ├── SafeImage.tsx         # Resilient image component with fallback UI
│   │   ├── TestimonialsSection.tsx # Traveler testimonials
│   │   └── UmrahPackagesSection.tsx # 3-tier Umrah pilgrimage comparison
│   ├── data/
│   │   └── safareData.ts         # Structured destinations, packages & content data
│   ├── utils/
│   │   ├── journeyFilter.ts      # Filtering, search summary & form validation logic
│   │   └── journeyFilter.test.ts # Unit tests for filter & validation utilities
│   ├── App.tsx                   # Root application layout & state orchestration
│   ├── index.css                 # Tailwind v4 theme tokens & base styles
│   └── main.tsx                  # React DOM entry point
├── .env.example                  # Environment variable template
├── index.html                    # HTML entry point & SEO/OG metadata
├── metadata.json                 # App metadata
├── package.json                  # Dependencies & npm scripts
├── tsconfig.json                 # TypeScript configuration
└── vite.config.ts                # Vite & asset copy plugin configuration
```

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- `npm` (bundled with Node.js)

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/marcelo03-hub/safare.git
   cd safare
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Configure environment variables** *(optional for static UI preview)*

   Copy `.env.example` to `.env` and fill in your values if integrating server-side Gemini API features:

   ```bash
   cp .env.example .env
   ```

   ```env
   GEMINI_API_KEY="MY_GEMINI_API_KEY"
   APP_URL="MY_APP_URL"
   ```

4. **Start the development server**

   ```bash
   npm run dev
   ```

   The app will be available at `http://localhost:3000`.

---

## 📜 Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server on port `3000` (`0.0.0.0`) |
| `npm run build` | Build the production bundle into `dist/` (and copy `src/assets` into `dist/src/assets`) |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run TypeScript type-checking (`tsc --noEmit`) |
| `npm run clean` | Remove build outputs (`dist` and `server.js`) |

### Running Unit Tests

Unit tests for search filtering, carousel indexing, and inquiry form validation live in `src/utils/journeyFilter.test.ts`:

```bash
npx tsx --test src/utils/journeyFilter.test.ts
```

---

## 📬 Contact

- **Email:** concierge@safaretravel.com
- **Phone:** +62 21 5099 8420
- **Office:** Kemang Raya Concierge Suite, South Jakarta · Partner Desk in Jeddah & Istanbul

---

<p align="center">
  <strong>SAFARÉ</strong> — <em>Beyond the Journey, Closer to Allah</em>
</p>
