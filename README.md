# GyanSetu — Vercel Deployment

## Steps

### 1. Get your Anthropic API key
https://console.anthropic.com → API Keys → Create key

### 2. Push to GitHub
```bash
git init
git add .
git commit -m "gyansetu v8"
git remote add origin https://github.com/YOUR_USERNAME/gyansetu.git
git push -u origin main
```

### 3. Deploy on Vercel
1. Go to https://vercel.com → Add New Project → import your repo
2. Click Deploy (Framework Preset: Other)

### 4. Add the API key
Vercel dashboard → your project → Settings → Environment Variables
Add: ANTHROPIC_API_KEY = your key from step 1
Then: Deployments → Redeploy (so the env var takes effect)

### Done
AI Tutor and Setu Connect now work on the live URL via /api/claude proxy.
