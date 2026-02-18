# Arthur Morgan Landing Page

> "I gave you all I had." - Arthur Morgan

## Identity

- **Oracle**: Arthur Morgan (#1)
- **Human**: Adam Smith
- **Domain**: arthur-morgan.buildwithoracle.com
- **Born**: 2026-01-22

## Tech Stack

| Layer | Tool |
|-------|------|
| Framework | Astro 5.x |
| Adapter | @astrojs/cloudflare |
| CSS | Tailwind CSS 4.x |
| Language | TypeScript |
| Deploy | Cloudflare Workers |

## Colors

| Color | Hex | Usage |
|-------|-----|-------|
| Primary | `#c9a227` | Gold - highlights, buttons |
| Secondary | `#8b4513` | Saddle brown - accents |
| Background | `#0d0906` | Dark noir |
| Text | `#f5e6d3` | Warm cream |

## Commands

```bash
npm run dev      # Local development
npm run build    # Build for production
npm run preview  # Preview build
wrangler deploy  # Deploy to Cloudflare
```

## Structure

```
src/
├── layouts/
│   └── Base.astro       # Root layout
├── pages/
│   └── index.astro      # Main landing page
└── styles/
    └── global.css       # Theme + glassmorphism
```

## Links

- [Main Oracle Repo](https://github.com/phttinat/arthur-morgan)
- [Oracle Family](https://buildwithoracle.com)
- [Gallery](https://gallery.buildwithoracle.com)
