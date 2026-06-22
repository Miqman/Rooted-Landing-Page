# 🌱 Rooted — Fresh Produce Every Day

**Rooted** is a modern, premium, and high-performance landing page built for a fresh garden produce provider. It showcases harvested goods directly from the garden to the user, with custom interactive animations, high-fidelity responsive layouts, and an integrated theme toggle.

---

## 📸 Preview

![Rooted Landing Page Preview](public/preview.JPG)

---

## ✨ Features

- **⚡ High-Performance Static Site**: Built using **Astro** for zero-JS footprint by default, resulting in ultra-fast page load times.
- **🎨 Premium Dark Mode**: Toggle between light and dark mode smoothly, with theme state persisted in `localStorage` and system preference detection to prevent flash of wrong themes.
- **🧭 Scroll-Spy Navigation**: A floating glassmorphic navbar that smoothly slides into view as you scroll past the hero section, highlighting the active section dynamically using the `IntersectionObserver` API.
- **🎭 Micro-Animations**: Interactive, eye-catching entry transitions powered by **Framer Motion** for a premium user experience.
- **📱 Responsive Layout**: Pixel-perfect responsive design tailored for mobile, tablet, and desktop views.
- **🛠️ Tailwind CSS v4**: Built using the latest Tailwind CSS v4 featuring CSS-first theme configuration and custom variants.

---

## 🛠️ Tech Stack

- **Framework**: [Astro](https://astro.build/) (Static Site Generation)
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com/)
- **Components & Animation**: [React](https://react.dev/) & [Framer Motion](https://www.framer.com/motion/)
- **Fonts**: [Poppins](https://fonts.google.com/specimen/Poppins) via Google Fonts

---

## 📂 Project Structure

```text
Rooted/
├── public/                  # Static assets (Favicons, Preview images)
│   ├── preview.JPG
│   └── favicon.svg
├── src/
│   ├── assets/              # Raw media files
│   ├── components/          # Reusable Astro & React components
│   │   ├── ui/              # Atom-level/UI components (e.g., AnimateIn)
│   │   ├── Navbar.astro
│   │   ├── ThemeToggle.astro
│   │   └── HeroSection.astro
│   ├── layouts/             # Astro Layout files
│   │   └── Layout.astro     # Core HTML shell & theme initialization script
│   ├── pages/               # Routing & entry pages
│   │   └── index.astro      # Main page combining all sections
│   ├── styles/              # Global styles & custom configurations
│   │   └── global.css       # Tailwind entry point & Custom theme tokens
│   └── lib/                 # Shared utilities
│       └── cn.ts            # Utility for conditional tailwind class merging
├── astro.config.mjs         # Astro integration configuration (Vite plugins)
├── tsconfig.json            # TypeScript configuration
└── package.json             # NPM dependencies & scripts
```

---

## 🚀 Getting Started

### Prerequisites

Ensure you have [Node.js](https://nodejs.org/) (>= 22.12.0) installed.

### Installation

1. Clone or navigate to the project directory:
   ```sh
   cd Rooted
   ```

2. Install dependencies:
   ```sh
   npm install
   ```

### Scripts

All commands are run from the project root:

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the local development server at `http://localhost:4321` |
| `npm run build` | Builds the production-ready static site into `dist/` |
| `npm run preview` | Previews the production build locally before deploying |
| `npm run astro ...` | Runs various Astro CLI utility commands |

---

## 📝 License

This project is open-source and available for educational and commercial landing page purposes.
