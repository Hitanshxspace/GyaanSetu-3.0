# GyanSetu — Vercel Deployment Guide

## Deploy in 3 steps

### 1. Push to GitHub
Create a new GitHub repo and push this folder.

### 2. Import to Vercel
- Go to vercel.com → New Project → Import your GitHub repo
- Framework: **Other** (no framework)
- Root directory: leave as `/`

### 3. Add your Groq API Key
In Vercel dashboard → Your Project → **Settings → Environment Variables**:

| Name | Value |
|------|-------|
| `GROQ_API_KEY` | `gsk_your_key_here` |

Then **Redeploy** — done! Your site is live and the API key is hidden server-side.

---

## Local testing (without Vercel)
Just open `public/index.html` in your browser. It will prompt you for your Groq API key the first time, which is saved in localStorage.

## File structure
```
gyansetu-vercel/
├── public/
│   └── index.html       ← The full GyanSetu app
├── api/
│   └── ai.js            ← Serverless proxy (keeps API key secret)
├── vercel.json          ← Routing config
└── README.md
```
