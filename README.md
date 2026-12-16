# iPhone vs AAPL

What every iPhone's launch price would be worth today if it had been put into Apple stock on launch day instead.

![Demo: the headline total, the dividend switch, the calculator slider and the "your iPhones" picker](docs/demo.gif)

**Live site: https://aryankori.github.io/apple-stock-vs-iphone/**

## Quickstart

Open the live site, or run it locally (tested with Node 24; CI uses Node 22):

```sh
git clone https://github.com/aryankori/apple-stock-vs-iphone.git && cd apple-stock-vs-iphone && npm ci && npm run dev
```

The site then runs at http://localhost:3000.

## Why it exists

"You should have bought Apple stock instead of the iPhone" is an old joke, and most answers to it are a single article or chart with one total. This project works it out for each of the 53 US iPhone launches from 2007 to 2026, from real daily AAPL prices, and lets you check the maths for any phone, any amount or your own upgrade history. The numbers update whenever the site is rebuilt with fresh prices.

## How it compares

| Source | What it does |
|---|---|
| [TechCrunch, 15 Sep 2023](https://techcrunch.com/2023/09/15/one-meeeelion-dollars-muuhahahahaha/) | One article: the total for buying AAPL instead of each iPhone, at that day's price. |
| [r/dataisbeautiful chart](https://www.reddit.com/r/dataisbeautiful/comments/16hzfoj/oc_how_much_would_you_have_if_you_bought_apple/) | One static chart of the same idea, at the date it was posted. |
| This project | Per-model results from the daily AAPL history, rebuilt with each deploy, a dividend reinvestment switch, a calculator for any amount and date, a picker for the phones you owned, and CSV and Excel downloads. |

## What the site shows

| Section | What you can do |
|---|---|
| Headline | The total spent on all 53 iPhones, and what the same money in AAPL is worth now. |
| Price chart | The AAPL price since 2007, with a dot on each iPhone launch day. Log or linear scale, and four time ranges. |
| Calculator | Pick an iPhone, or drag the slider through time: shares bought, value today, gain, multiple and annual return. A second mode takes any amount on any date. |
| Rankings | The multiple or the value today of every model, in release order. |
| Your iPhones | Tick the phones you owned and see what they would be worth as AAPL. Copy a share link. |
| Data | Sort and filter the full table, and download it as CSV or Excel. |
| Method | The formulas, assumptions and limits. |

The **Reinvest dividends** switch changes every number on the page. Off: share price only. On: each dividend is reinvested in AAPL (Yahoo Finance dividend-adjusted close). Taxes and fees are not included.

### Formulas

For each iPhone:

- Shares bought = launch price / AAPL close on launch day
- Value today = shares bought x latest AAPL close
- Gain = value today - launch price
- Multiple = value today / launch price, and ROI = multiple - 1
- Annual return (CAGR) = multiple ^ (1 / years held) - 1

Prices are split-adjusted (7-for-1 in June 2014, 4-for-1 in August 2020). If a launch day was not a trading day, the model uses the last close before it.

## Usage

Refresh the AAPL price history and run the site:

```sh
npm run fetch-data
npm run dev
```

`npm run fetch-data` prints the latest close it saved, for example:

```text
AAPL 328.94 on 2026-12-15; 5020 trading days from query2.finance.yahoo.com
```

It writes `src/data/aapl.json`, which the site bundles at build time. The repository keeps a snapshot of that file, so the site still builds if Yahoo Finance is not reachable.

To update the downloadable Excel workbook with the current AAPL price:

```sh
uv run --no-project --with openpyxl python update_sheet.py
```

It updates `outsourced-apple-sheet.xlsx` in the repository root and in `public/`, and also saves a copy to your `~/Downloads` folder.

## Project structure

```text
.github/workflows/deploy.yml   Build, test and publish to GitHub Pages
scripts/fetch-aapl.mjs         Download the daily AAPL price history
src/App.tsx                    Page layout and shared state
src/components/                Page sections and charts
src/data/aapl.json             AAPL daily history (generated, snapshot committed)
src/data/iphones.ts            The 53 models: US launch date and base price
src/lib/                       Calculations, scales, formatting, hooks, tests
public/                        Favicon and the downloadable Excel workbook
update_sheet.py                Updates the Excel workbook with the current price
test_system.py                 Checks the workbook and its dataset
```

## Tests

```sh
npm test
uv run --no-project --with openpyxl python test_system.py
```

`npm test` runs 8 Vitest tests, including one that checks every stored launch-day close against the price history (within 0.5%). `test_system.py` checks the workbook formulas and dataset.

## Tech stack

- TypeScript, React 18, Vite 6, Tailwind CSS 3
- Vitest for unit tests
- Node script for the price download (Yahoo Finance chart endpoint)
- Python 3 with openpyxl for the Excel workbook
- GitHub Actions and GitHub Pages for deployment

## Status

Active. The site and data work as described. Known limits: launch prices are US base-model prices, and the model ignores taxes, fees and currency.

## Credits

The original spreadsheet idea is by [Outsourced](https://steamcommunity.com/id/Outsourced/). The website, data pipeline and tests are by [aryankori](https://github.com/aryankori).

This project is not investment advice. Past returns do not predict future returns.

## Licence

MIT. See [LICENSE](LICENSE).
