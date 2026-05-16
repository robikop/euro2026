# Eurovision 2026 Grand Final Ranker 🎤

Rate all 25 Grand Final songs using the official Eurovision points system (12, 10, 8–1).

## Deploy to Vercel

### Option A: Via GitHub (recommended)
1. Create a new repo on GitHub
2. Push this folder to it:
   ```bash
   cd eurovision-2026
   git init
   git add .
   git commit -m "Eurovision 2026 ranker"
   git branch -M main
   git remote add origin https://github.com/YOUR_USER/eurovision-2026.git
   git push -u origin main
   ```
3. Go to [vercel.com/new](https://vercel.com/new)
4. Import your GitHub repo
5. Click **Deploy** — done! You'll get a URL like `eurovision-2026.vercel.app`

### Option B: Via CLI (fastest)
```bash
npm i -g vercel
cd eurovision-2026
vercel
```
Follow the prompts. Takes 30 seconds.

### Custom domain (optional)
In Vercel dashboard → Settings → Domains → add your domain.

## How it works
- Single HTML file, zero dependencies, zero build step
- Ratings saved in localStorage (per device)
- Flags loaded from flagcdn.com with fallback
- Mobile-first, works on all browsers

## Features
- All 25 Grand Final songs with artist, country, flag
- Betting odds from eurovisionworld.com (as of May 16, 2026)
- Sort by: performance order / your ranking / bookmaker odds
- Official Eurovision point allocation: 12, 10, 8, 7, 6, 5, 4, 3, 2, 1
- Progress bar showing how many songs you've rated
- Reset all ratings option
