# 🔮 Palmistry — AI Palm Reading

Snap or upload a photo of your palm and get an AI-generated palm reading. Built with
React + Vite, with a small serverless function that talks to Claude's vision model so
your API key never touches the browser.

> For entertainment only — palmistry is for fun, not prediction.

---

## What's inside

```
palm-reader/
├─ api/reading.js      ← serverless function (holds your secret API key)
├─ src/PalmReader.jsx  ← the app UI + logic
├─ src/main.jsx        ← React entry point
├─ src/index.css       ← base styles
├─ index.html
├─ package.json
└─ .env.example        ← copy to .env and add your key
```

---

## Run it locally

You need [Node.js](https://nodejs.org) 18 or newer.

```bash
npm install
npm run dev
```

This starts the front end. To also run the `/api/reading` backend locally, use Vercel's
dev server (see below), since plain `vite` only serves the front end.

```bash
npm install -g vercel
cp .env.example .env      # then edit .env and paste your real key
vercel dev
```

Open the URL it prints (usually http://localhost:3000).

---

## Put it on GitHub

1. Create a new **empty** repository on GitHub (no README, since you already have one).
2. In this folder, run:

```bash
git init
git add .
git commit -m "Initial commit: AI palm reader"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/palm-reader.git
git push -u origin main
```

Your `.env` with the secret key is ignored by git, so it won't be uploaded. Good.

---

## Deploy it live (free, ~2 minutes)

1. Go to [vercel.com](https://vercel.com) and sign in with GitHub.
2. Click **Add New → Project**, pick your `palm-reader` repo, and import it.
3. Under **Environment Variables**, add:
   - Name: `ANTHROPIC_API_KEY`
   - Value: your key from https://console.anthropic.com
4. Click **Deploy**. Done — you get a public URL.

(Netlify works too; the function in `api/` is Vercel-style, so on Netlify you'd move it
to `netlify/functions/` with a small signature change.)

---

## Customize

- **Reading style/length:** edit the `prompt` text in `src/PalmReader.jsx`.
- **Model:** change the `model` string in `api/reading.js`.
- **Look & feel:** all colors live in the `C` object near the top of `PalmReader.jsx`.
