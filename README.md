# React Portfolio Template

A reusable React + Vite starter for developer portfolios. Drop in your content, deploy to GitHub Pages (workflow included), and iterate quickly.

## Features

- Responsive layout with hero, skills, projects, contact, and thank-you sections
- Auto light/dark theme toggle with localStorage + system preference fallback
- Project data driven by `src/data/projects.js` for easy edits
- Font Awesome + Google Fonts pre-wired
- GitHub Actions workflow (`.github/workflows/deploy.yml`) ready to build and ship to GitHub Pages

## Getting Started

```bash
npm install
npm run dev
```

Visit `http://localhost:5173` to preview.

## Customize It

1. **Update copy** – Edit `src/App.jsx` to change your name, intro text, about blurb, and social links.
2. **Projects** – Modify `src/data/projects.js` with your real projects (title, description, features, demo/code links, image URLs).
3. **Skills** – Adjust icons or list inside `src/components/SkillsCard.jsx`.
4. **Styling** – Tweak colors, spacing, or typography in `src/index.css`.
5. **Assets** – Replace placeholder images with hosted screenshots (local files or remote URLs).

## Deploy

This repo includes a Pages workflow. To deploy:

1. Push to GitHub.
2. In repo settings → Pages, select “GitHub Actions” as the source.
3. The workflow installs deps, runs `npm run build`, and publishes the `dist/` bundle automatically.

Want to host elsewhere? Run `npm run build` and upload the `dist/` folder to any static host (Netlify, Vercel, S3, etc.).

## License

MIT © You. Use freely, customize heavily, and ship your story.
