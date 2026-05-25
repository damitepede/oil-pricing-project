# MacroLens 🛢️
**Commodity Scenario & Sentiment Engine**

A browser-based decision-support tool that models how macro factors drive WTI crude oil prices, generates real-time scenario analysis, and delivers AI-synthesized client briefings.

Built for Sales & Trading and Bloomberg Analytics interview contexts.

---

## What it does

| Module | Description |
|---|---|
| **Ticker Strip** | Live-ticking WTI, USD Index, Gold, S&P 500 with sparklines |
| **Correlation Matrix** | 30-day rolling Pearson heatmap — Oil vs macro factors |
| **What-If Analysis** | OLS regression stress-test with client-context framing |
| **News Pulse** | AI-analyzed headlines + auto-generated client briefing note |
| **Oil Gauge** | Semicircular speedometer vs base price |
| **Methodology** | Data source transparency (Bloomberg-relevant signal) |

---

## Tech stack

- **React 18** + **Vite** — fast dev server, optimized production build
- **Claude API** (claude-sonnet-4) — news generation + client briefing
- No other dependencies — pure React, no charting libraries

---

## Run locally

```bash
# 1. Install dependencies
npm install

# 2. Start dev server
npm run dev
# → opens at http://localhost:5173
```

---

## Deploy to Vercel

### Option A — Vercel CLI (fastest)

```bash
# Install Vercel CLI once
npm install -g vercel

# Deploy from the project folder
vercel

# Follow the prompts:
# - Set up and deploy? Y
# - Which scope? (your account)
# - Link to existing project? N
# - Project name: macrolens
# - In which directory is your code? ./
# - Want to override settings? N

# Your app is live at: https://macrolens-xxx.vercel.app
```

### Option B — Vercel Dashboard (no CLI)

1. Push this folder to a GitHub repository
2. Go to [vercel.com](https://vercel.com) → **Add New Project**
3. Import your GitHub repo
4. Vercel auto-detects Vite — no config needed
5. Click **Deploy**

---

## Project structure

```
macrolens/
├── index.html              ← HTML entry point (Vite reads this)
├── vite.config.js          ← Vite config (React plugin)
├── package.json            ← Dependencies and scripts
├── public/
│   └── favicon.svg
└── src/
    ├── main.jsx            ← Mounts React into #root
    ├── App.jsx             ← Root component — layout + live price ticks
    ├── index.css           ← Global reset + range slider styles
    ├── constants.js        ← All shared data (colours, prices, clients, news)
    ├── utils.js            ← predict(), genSpark(), sparkPath(), claudeCall()
    └── components/
        ├── Primitives.jsx  ← Panel, Label, Mono, SentimentTag
        ├── Ticker.jsx      ← Price card with sparkline
        ├── Heatmap.jsx     ← Correlation matrix
        ├── ScenarioPanel.jsx ← What-If sliders + OLS result
        ├── NewsPulse.jsx   ← AI news + client briefing
        ├── OilGauge.jsx    ← SVG speedometer
        └── Methodology.jsx ← Data transparency footer
```

---

## Interview framing

**For BofA Global Markets:**
> "I built a macro scenario tool in React that models WTI crude price sensitivity to three factors — the dollar, gold, and the S&P 500 — using an OLS regression with empirically calibrated coefficients. It includes a live correlation heatmap and an AI-powered news sentiment feed. The idea was to replicate the kind of what-if analysis a trader runs before a position — if USD strengthens 5%, what's my oil exposure?"

**For Bloomberg Sales & Analytics:**
> "MacroLens is a client analytics engine that translates raw macro data into actionable narrative — the same value proposition as the Terminal. It stress-tests oil price scenarios, scores market sentiment across live headlines, and auto-generates a two-sentence client briefing note. The Methodology panel documents data sources and model assumptions, which I included specifically because data integrity is central to Bloomberg's product."

---

*For illustrative purposes only. Not investment advice.*
