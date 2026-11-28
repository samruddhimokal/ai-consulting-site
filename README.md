# AI Consulting Sample Site

A one-page static website for a fictional AI consultancy (Fieldnote AI).
Built to demo two things: pushing code to GitHub and deploying on Vercel.

There is no build step. The whole site is `index.html`.

## Push to GitHub

1. Create a new empty repository on github.com (no README, no .gitignore).
2. Open a terminal in this folder and run:

```bash
git init
git add .
git commit -m "Initial commit: AI consulting sample site"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/ai-consulting-site.git
git push -u origin main
```

## Deploy on Vercel

1. Go to vercel.com and sign in with GitHub.
2. Click **Add New**, then **Project**.
3. Import the `ai-consulting-site` repository.
4. Leave every setting on its default (Framework Preset: Other) and click **Deploy**.

## Show auto-deploy

Change `Version 1` to `Version 2` in the footer of `index.html`, then:

```bash
git add .
git commit -m "Update footer version"
git push
```

Vercel redeploys on its own within a minute.
