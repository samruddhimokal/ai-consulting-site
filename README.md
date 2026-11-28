# Nova AI Consulting — Demo Site

A simple static landing page (plain HTML + CSS, no build step) used to demo pushing code to GitHub and deploying on Vercel.

## Run locally
Open `index.html` in your browser.

## Push to GitHub
```bash
git init
git add .
git commit -m "Initial commit: AI consulting landing page"
git branch -M main
git remote add origin https://github.com/<your-username>/ai-consulting-site.git
git push -u origin main
```

## Deploy on Vercel
1. Go to https://vercel.com/new and sign in with GitHub.
2. Import the `ai-consulting-site` repository.
3. Framework preset: **Other** (no build command, output directory = root).
4. Click **Deploy**. Every future `git push` to `main` redeploys automatically.
