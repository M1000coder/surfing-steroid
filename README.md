# 🏄 Surfing Steroid

**Board volume, waves and session timing dialled in.**

Twelve calculators with real formulas, live results, favourites, copyable summaries and JSON import/export — in one file that runs entirely in your browser. Built for surfers and bodyboarders who want the number now, not another account.

![Surfing Steroid](assets/hero.svg)

## Try it

Open `index.html`, or use the live page: https://m1000coder.github.io/surfing-steroid/

Pick a tool, type your numbers, read the result. Star your favourites; they are remembered on this device only.

## The 12 tools

- **Board volume guide** (litres)
- **Wave period power** (kW/m)
- **Paddle out time** (minutes)
- **Session waves** (waves)
- **Wetsuit thickness** (mm)
- **Board length cm** (cm)
- **Tide surf window** (hours)
- **Sunscreen reapply** (applications)
- **Trip cost per wave** (€/wave)
- **Fin area guide** (cm²)
- **Duck dive depth** (m)
- **Forecast score** (/10)

## Honest limits

- Estimates from standard formulas and the assumptions shown in each field — verify critical values (safety, health, money) before acting.
- Nothing is uploaded: no account, no tracking, works offline after first load.
- Data lives in your browser's localStorage; export JSON to keep a copy.

## Run the tests

```bash
node tests/test.js
```
