# Alby — Portfolio

A React + Vite + Tailwind + Framer Motion portfolio site.

## Run locally

```bash
npm install
npm run dev
```

## Deploy to Netlify

**Option A — drag and drop (fastest, no Git needed)**
1. Run `npm install` then `npm run build` on your machine. This creates a `dist` folder.
2. Go to https://app.netlify.com/drop
3. Drag the `dist` folder onto the page. Netlify will host it instantly and give you a live URL.

**Option B — connect a Git repo (recommended for future updates)**
1. Push this folder to a new GitHub repository.
2. In Netlify: "Add new site" → "Import an existing project" → pick your repo.
3. Build command: `npm run build`
4. Publish directory: `dist`
5. Deploy. Every future `git push` will auto-redeploy.

(The `netlify.toml` file already has these build settings saved, so Netlify will pick them up automatically with Option B.)

## Edit content

- `src/App.jsx` — all sections, copy, and project data live here.
- `src/index.css` — global styles, font, and the gradient text class.
