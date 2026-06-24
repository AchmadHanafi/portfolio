# Achmad Hanafi — Portfolio

Personal portfolio website built with **Vue.js 3** + **Vite**, deployable to **Vercel**.

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 📁 Project Structure

```
src/
├── assets/
│   └── css/
│       └── main.css          # Global CSS & design tokens
├── components/
│   ├── NavBar.vue            # Sticky navigation
│   ├── HeroSection.vue       # Hero with terminal animation
│   ├── AboutSection.vue      # About + education + meta
│   ├── SkillsSection.vue     # Skills grid + proficiency bars
│   ├── ExperienceSection.vue # Timeline & achievements
│   ├── ProjectsSection.vue   # Filterable project cards
│   ├── ContactSection.vue    # Contact form + links
│   └── FooterSection.vue     # Footer
├── App.vue                   # Root component
└── main.js                   # Entry point
index.html
vite.config.js
vercel.json
```

## 🌐 Deploy to Vercel

### Option 1 — Vercel CLI
```bash
npm i -g vercel
vercel
```

### Option 2 — Vercel Dashboard
1. Push this repo to GitHub
2. Go to [vercel.com](https://vercel.com) → **New Project**
3. Import your GitHub repository
4. Vercel auto-detects Vite — click **Deploy**

`vercel.json` is already configured for SPA routing.

## 🛠️ Tech Stack

- **Vue.js 3** (Composition API)
- **Vite 5** (build tool)
- **Pure CSS** (no UI framework — custom design tokens)
- **Google Fonts** — Space Grotesk + Inter + JetBrains Mono
- **Vercel** (hosting)

## ✏️ Customization

- Update personal data in each component's `<script setup>`
- Change colors in `src/assets/css/main.css` `:root` variables
- Add/remove projects in `ProjectsSection.vue`
