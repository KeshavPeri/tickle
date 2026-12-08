# TICKle

A daily Wordle-style game for people who follow the stock market. You get one mystery stock's price chart and six guesses. Every guess tells you how close you are on sector, industry, price, one-year return and dividend.

[![TICKle demo](docs/media/tickle-demo.gif)](docs/media/tickle-demo.mp4)

**Play it:** [keshavperi.github.io/tickle](https://keshavperi.github.io/tickle/) · [Watch the demo](docs/media/tickle-demo.mp4)

Two people play it every day.

## What it does

- One stock a day from a universe of 400 large US companies. Everyone gets the same puzzle.
- Switch the chart between one month, six months and one year.
- Each guess scores five clues as a match, close or far, so you can narrow it down.
- Optional hints: the sector, the industry, or a blurred company logo.
- When you solve it you see the company's latest headlines and a spoiler-free result to share.

## How it works

The game is a plain static website on GitHub Pages: one HTML file, one script and one stylesheet, with no framework and no build step. All the market data is prepared ahead of time, so the page only reads small JSON files.

A nightly GitHub Actions job fetches prices from Yahoo Finance and headlines from Google News, writes a snapshot file per stock, and picks the next day's puzzle. Nothing needs a server, an account or a paid API.

## How I built it

I designed the game and the data pipeline and built it with Claude Code. I wrote the rules and the look; Claude wrote the code to that brief, and I tested each version by playing it. The repo's `CLAUDE.md` is the brief Claude works from.

## Tech

HTML, CSS, vanilla JavaScript, Node.js scripts, GitHub Actions, GitHub Pages.

---

## For developers

Serve the game locally from the repo root:

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080.

Data scripts (Node 20+, run from the repo root):

```bash
node scripts/update_daily.mjs
node scripts/batch_build.mjs
node scripts/validate_data.mjs
```

`FINNHUB_KEY` is optional and only used for company logos. See `CLAUDE.md` for the data layout and how the clue scoring works.
