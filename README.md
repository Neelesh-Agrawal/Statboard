# Statboard — Metrics Dashboard Builder

> Day 67 of Ship69. Build a beautiful live metrics dashboard in seconds. No backend, no API keys.

## What it does

Pick a metric type, set your values, and watch a live dashboard build itself — complete with sparkline charts, goal progress rings, trend indicators, and a live mode that ticks numbers in real time.

## Features

- **6 metric types** — Revenue, Users, Signups, Errors, Conversions, Custom
- **Realistic sparklines** — 30-day SVG charts with trend-matched variance, weekday patterns, and anomaly injection
- **Live mode** — numbers tick up/down every 2s simulating real-time data
- **Goal progress** — progress bar + percentage per card
- **Trend badges** — ▲ Up / ▼ Down / ≈ Mixed with percentage change
- **Export HTML** — download a standalone dashboard file, no dependencies
- **Summary bar** — total metrics, trending up/down, avg goal progress, goals hit
- **3 demo cards** seeded on load so it never looks empty

## Stack

- Vanilla HTML/CSS/JS — zero dependencies
- No API calls — fully client-side
- Vercel static hosting

## Deploy

1. Push to GitHub repo named `statboard`
2. Connect to Vercel
3. Deploy — no env vars needed

## Data generation

Sparklines use a custom algorithm:
- Trend direction (up/down/volatile) drives the overall slope
- Weekday/weekend variance (5–8% dip on weekends)
- Gaussian noise layer for realism
- One anomaly spike injected at ~60% through the period
- Live mode adds ±0.8% delta every 2 seconds

---

Built during [Ship69](https://ship69.dev) · design engineering portfolio challenge
