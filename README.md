# 2027 Wire-Free Robot Lawn Mower Specs, Slope Ratings & Regional Price Dataset (CC BY 4.0)

## Peak-Summer Australia & New Zealand Benchmark (Dec 2026 - Feb 2027, AUD incl. GST)
- **[Australia & New Zealand Summer 2026-2027 Guide (`AUSTRALIA-NZ-SUMMER-2026-2027.md`)](./AUSTRALIA-NZ-SUMMER-2026-2027.md)** — live AUD store prices (GOKO M6 AWD A$3,999 / 90% slope, Mammotion Yuka Mini 2 A$2,299, Luba Mini 2 AWD A$3,499, Luba 3 AWD A$4,899, Anthbot M5 LiDAR from A$1,599), Sir Walter Buffalo & Kikuyu cut heights, and AU/NZ shipping checks.
- **[AU/NZ Summer Prices CSV (`data/au-nz-summer-2026-27-prices.csv`)](./data/au-nz-summer-2026-27-prices.csv)**
- Live boards: [Australia (AUD)](https://bestrobotmower.co/au?utm_source=github-readme-anz) | [New Zealand](https://bestrobotmower.co/nz?utm_source=github-readme-anz) | [AU Summer Deals](https://bestrobotmower.co/au/summer-deals?utm_source=github-readme-anz)


Open, citation-backed dataset of **79 wire-free robot lawn mowers** (RTK-GNSS, 360-degree 3D LiDAR, Tri-Fusion, and AI Vision) with manufacturer-verified lawn coverage (m2), maximum slope ratings (%), cutting width (cm), cutting height range (mm) for grass-type compatibility (Buffalo, Kikuyu, Bermuda, Tall Fescue, Ryegrass), and daily-verified regional store pricing across **US (USD), Australia & New Zealand (AUD), Canada (CAD), UK (GBP), Germany, Netherlands & France (EUR)**.

- **Interactive 30-Second Yard, Slope & Grass-Type Matcher:** [https://bestrobotmower.co/matcher](https://bestrobotmower.co/matcher)
- **3-Year Robot Mower vs Lawn Service ROI Calculator:** [https://bestrobotmower.co/roi-calculator](https://bestrobotmower.co/roi-calculator)
- **2027 RTK vs 3D LiDAR vs AI Vision Benchmark:** [BENCHMARK-2027-RTK-VS-LIDAR.md](https://github.com/founden-bot/robot-lawn-mower-2027-dataset/blob/main/BENCHMARK-2027-RTK-VS-LIDAR.md)
- **Live Remote MCP Server (Streamable HTTP for AI Assistants):** `https://bestrobotmower.co/api/mcp`
- **Live Daily Dataset & Price History:** [https://bestrobotmower.co/dataset](https://bestrobotmower.co/dataset)
- **Regional Daily Price Boards:** [Australia (AUD)](https://bestrobotmower.co/au) | [New Zealand](https://bestrobotmower.co/nz) | [Canada (CAD)](https://bestrobotmower.co/ca) | [UK (GBP)](https://bestrobotmower.co/uk) | [Germany (EUR)](https://bestrobotmower.co/de) | [Netherlands (EUR)](https://bestrobotmower.co/nl) | [France (EUR)](https://bestrobotmower.co/fr)
- **Permanent Zenodo Archive DOI:** `10.5281/zenodo.24970954`
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

## Files Included

| File | Description | Format |
| :--- | :--- | :--- |
| `data/mowers-2027.csv` | Full 79-model 2027 specification, slope, cutting height (mm), score, and live USD price snapshot | CSV |
| `data/mowers-2027.json` | Machine-readable JSON with source URLs for every specification and live price check | JSON |
| `data/regional-prices-dec-2026.csv` | Live multi-country store reads across AU (AUD), CA (CAD), UK (GBP), DE/NL/FR (EUR) | CSV |

## Top 15 Scored Wire-Free Robot Mowers (Snapshot: Dec 2026 / 2027 Season)

| Model | Navigation | Max Area | Max Slope | Cut Height | Live US Price | Score |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| [Yarbo Y40 Lawn Mower Pro](https://bestrobotmower.co/mowers/yarbo-y40-lawn-mower-pro) | RTK + Vision | 24281 m2 | 70% | 20-100 mm | $5999 | 4.6/5 |
| [Dreame Roboticmower A3 AWD Pro 3500](https://bestrobotmower.co/mowers/dreame-roboticmower-a3-awd-pro-3500) | LiDAR + Vision | 3500 m2 | 80% | 30-100 mm | $1889.99 | 4.5/5 |
| [Dreame Roboticmower A3 AWD Pro 5000](https://bestrobotmower.co/mowers/dreame-roboticmower-a3-awd-pro-5000) | LiDAR + Vision | 5000 m2 | 80% | 30-100 mm | $2449.99 | 4.5/5 |
| [Mammotion Luba 3 AWD](https://bestrobotmower.co/mowers/mammotion-luba-3-awd) | LiDAR + RTK + Vision | 3000 m2 | 80% | 25-70 mm | See store | 4.5/5 |
| [Mammotion Luba 3 AWD 5000](https://bestrobotmower.co/mowers/mammotion-luba-3-awd-5000) | LiDAR + RTK + Vision | 5000 m2 | 80% | 25-70 mm | $3299 | 4.5/5 |
| [Lymow One Plus](https://bestrobotmower.co/mowers/lymow-one-plus) | RTK + Vision | 7001 m2 | 100% | 30-100 mm | $2599 | 4.5/5 |
| [Dreame A3 AWD 2000](https://bestrobotmower.co/mowers/dreame-a3-awd-2000) | LiDAR + Vision | 2000 m2 | 80% | 30-100 mm | $1529.99 | 4.4/5 |
| [Roborock RockMow X120H LiDAR](https://bestrobotmower.co/mowers/roborock-rockmow-x120h-lidar) | LiDAR + Vision | 2000 m2 | 80% | 40-90 mm | See store | 4.4/5 |
| [Mammotion Luba 2 AWD 5000](https://bestrobotmower.co/mowers/mammotion-luba-2-awd-5000) | RTK GNSS | 5000 m2 | 80% | 55-100 mm | $2299 | 4.3/5 |
| [Ecovacs Goat A3000 LiDAR](https://bestrobotmower.co/mowers/ecovacs-goat-a3000-lidar) | LiDAR + Vision | 3035 m2 | 50% | 30-90 mm | See store | 4.3/5 |
| [Segway Navimow X390](https://bestrobotmower.co/mowers/segway-navimow-x390) | RTK + Vision | 10118 m2 | 50% | 50-100 mm | $4499 | 4.3/5 |
| [MOVA LiDAX Ultra 3000 AWD](https://bestrobotmower.co/mowers/mova-lidax-ultra-3000-awd) | LiDAR + Vision | 3035 m2 | 80% | 30-99 mm | $2999 | 4.3/5 |
| [Ecovacs Goat A2000 LiDAR PRO](https://bestrobotmower.co/mowers/ecovacs-goat-a2000-lidar-pro) | LiDAR + Vision | 2023 m2 | 50% | 30-90 mm | $1329 | 4.3/5 |
| [Ecovacs Goat A3000 LiDAR PRO](https://bestrobotmower.co/mowers/ecovacs-goat-a3000-lidar-pro) | LiDAR + Vision | 3035 m2 | 50% | 30-90 mm | $2499.99 | 4.3/5 |
| [Segway Navimow X4](https://bestrobotmower.co/mowers/segway-navimow-x4) | RTK + Vision | 4047 m2 | 84% | 19-102 mm | $2499 | 4.3/5 |

## Query Live via MCP or JSON API

AI assistants (Claude, ChatGPT, Cursor, Goose) and scripts can read fresh morning store prices and stock directly without scraping:

- JSON API: `https://bestrobotmower.co/api/dataset/mowers.json`
- CSV Feed: `https://bestrobotmower.co/api/dataset/mowers.csv`
- Price History CSV (5,500+ daily store reads): `https://bestrobotmower.co/api/dataset/price-history.csv`
- MCP Endpoint: `https://bestrobotmower.co/api/mcp`

## Citation

> BestRobotMower.co (2026). *2027 Wire-Free Robot Lawn Mower Specs, Slope Ratings & Regional Price Dataset* [Dataset]. Creative Commons Attribution 4.0 International (CC BY 4.0). https://bestrobotmower.co/dataset (DOI: 10.5281/zenodo.24970954)

## Live Tools & Regional Deal Trackers

- **Verified Promo Codes & 12 Brand Deal Hubs:** https://bestrobotmower.co/codes (Mammotion, Segway Navimow, Husqvarna, Ecovacs, Worx, Roborock, Dreame, Yarbo, Sunseeker, Anthbot, MOVA, STIGA)
- **30-Second Yard, Slope & Grass-Type Matcher:** https://bestrobotmower.co/matcher
- **3-Year Robot Mower vs Lawn Service ROI Calculator:** https://bestrobotmower.co/roi-calculator
- **Remote MCP Server (Streamable HTTP, No API Key):** https://bestrobotmower.co/api/mcp
- **AI Context Endpoints:** https://bestrobotmower.co/llms.txt and https://bestrobotmower.co/llms-full.txt

## Price and performance benchmarks (13 December 2026)

36 open benchmarks cut from one day's store reads, each a page on GitHub Pages: Australia and New Zealand summer
buying (price per m², steep slopes, AWD, large blocks, small lawns, LiDAR, wire-free RTK, Kikuyu and Buffalo cut
height, sale price vs store list price, stock board, New Zealand delivery, score and area per A$1,000, and one page
per in-stock Australian model against its nearest rivals), the UK, Germany, France and the Netherlands (price per m²
and steep slopes), and the US holiday season (price per m² by lawn size, AWD, LiDAR, score per $1,000).

Index: https://founden-bot.github.io/robot-lawn-mower-2027-dataset/benchmarks/
(list as JSON: `docs/benchmarks/benchmarks.json`). Live prices: https://bestrobotmower.co

