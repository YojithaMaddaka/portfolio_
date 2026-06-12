# yojitha-maddaka-portfolio

Personal portfolio website for **Yojitha Maddaka** — Network & Desktop Engineer.

Built with Next.js 14 (App Router), Tailwind CSS, and TypeScript.  
Dark network-topology aesthetic with animated canvas hero, scroll-reveal sections, and skill-bar animations.

## Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Styling:** Tailwind CSS
- **Language:** TypeScript
- **Fonts:** JetBrains Mono + Inter (Google Fonts)
- **Animations:** CSS transitions + Canvas API (hero network graph)

## Sections

| Section | Description |
|---|---|
| Hero | Animated network topology canvas + tagline + CTAs |
| About | Bio, stats grid, terminal block |
| Experience | Internship at Hackerbook Technologies + Education timeline |
| Projects | 4 projects with metrics, tags, GitHub links |
| Skills | Animated skill bars across 3 categories + badge cloud |
| Certifications | 6 certs with status indicators and links |
| Contact | Email CTA + social links |

## Local Setup

```bash
# 1. Clone the repo
git clone https://github.com/YojithaMaddaka/yojitha-maddaka-portfolio.git
cd yojitha-maddaka-portfolio

# 2. Install dependencies
npm install

# 3. Start dev server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Build for Production

```bash
npm run build
npm start
```

No environment variables required — runs fully offline.

## Customisation

All content is in the component files under `/components`. Update:
- `Hero.tsx` — tagline and description
- `Experience.tsx` — internship bullets and education
- `Projects.tsx` — project cards
- `Skills.tsx` — skill names and percentages
- `Certifications.tsx` — cert list
- `Contact.tsx` — email and social links

## License

MIT
