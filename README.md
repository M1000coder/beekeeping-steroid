# 🐝 Beekeeping Steroid

**Hive, honey and winter stores counted calmly.**

Twelve calculators with real formulas, live results, favourites, copyable summaries and JSON import/export — in one file that runs entirely in your browser. Built for beekeepers and gardeners who want the number now, not another account.

![Beekeeping Steroid](assets/hero.svg)

## Try it

Open `index.html`, or use the live page: https://m1000coder.github.io/beekeeping-steroid/

Pick a tool, type your numbers, read the result. Star your favourites; they are remembered on this device only.

## The 12 tools

- **Honey yield per hive** (kg)
- **Winter stores needed** (kg)
- **Syrup to feed** (litres)
- **Hive inspection time** (minutes)
- **Varroa drop rate** (mites/day)
- **Treatment threshold share** (%)
- **Jars to fill** (jars)
- **Honey revenue** (€)
- **Colony growth** (bees)
- **Queen laying estimate** (eggs/day)
- **Apiary spacing area** (m²)
- **Sugar cost** (€)

## Honest limits

- Estimates from standard formulas and the assumptions shown in each field — verify critical values (safety, health, money) before acting.
- Nothing is uploaded: no account, no tracking, works offline after first load.
- Data lives in your browser's localStorage; export JSON to keep a copy.

## Run the tests

```bash
node tests/test.js
```
