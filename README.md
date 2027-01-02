# Robot lawn mower data for the 2027 buying season

> **Jan 2, 2027 Live Price Alert:** [Pre-CES 2027 Segway Navimow X3 Clearance (-43% to -56% US, In Stock) & Peak January AU/NZ Summer Stock](./PRE-CES-2027-CLEARANCE-AND-AUNZ-SUMMER.md) - Segway Navimow X330 ($1,299, was $2,299), X350 ($1,599, was $2,799), X390 ($1,999, was $4,499) at [BestRobotMower.co/deals](https://bestrobotmower.co/deals?utm_source=github&utm_medium=readme&utm_campaign=jan2027-ces-x3), plus live AU/NZ summer AUD & NZD stock from A$2,299 ([AU Summer Deals](https://bestrobotmower.co/au/summer-deals?utm_source=github&utm_medium=readme&utm_campaign=jan2027-summer-au) | [NZ Delivery](https://bestrobotmower.co/nz?utm_source=github&utm_medium=readme&utm_campaign=jan2027-summer-nz)).

> **New (January 2, 2027):** [Wire-Free RTK & 3D LiDAR Robot Mowers Compared by Slope, Acreage & Live Stock (AU/NZ Summer & US/EU Pre-Season)](./SLOPE-ACREAGE-WIRE-FREE-JAN2027.md) (verified live across AU, NZ, US, UK, DE, NL, and FR).

This 2026-12-30 snapshot covers **93 machines from 23 brands**. It includes 91 released automatic models, one announced model and one remote-controlled mower. Of the released automatic models, 51 had a current US price and confirmed stock. [Check current prices](https://bestrobotmower.co/) before buying.

## What will $1,000 buy for 5,000 square feet of grass?

- **[January 2027 Peak-Summer AU/NZ & Early-2027 Pre-Season Verified Stock Check](./JANUARY-2027-SUMMER-AND-PRESEASON.md)** (AUD, NZD, EUR, GBP, USD, CAD live dealer inventory as of Dec 31, 2026)

With a 20% slope, nine US models in the [30 December comparison](data/mower-lawn-fit-2026-12-30.csv) met those limits. The Anthbot M5 at $679 and M5 LiDAR at $949 have the same 500 m² area and 45% slope ratings. The $270 difference buys a change in navigation. The cheaper model uses satellite positioning with cameras. The other measures distances with a laser and uses cameras.

[All nine options](https://bestrobotmower.co/new-robot-mowers-2027?shop=us&lawn_m2=464.5152&min_slope_pct=20&max_price_local=1000&utm_source=github&utm_medium=dataset&utm_campaign=ces27us&utm_content=lawn-fit#compare) · [Eight with RTK satellite positioning](https://bestrobotmower.co/new-robot-mowers-2027?shop=us&lawn_m2=464.5152&min_slope_pct=20&max_price_local=1000&navigation=RTK&utm_source=github&utm_medium=dataset&utm_campaign=ces27us&utm_content=lawn-fit#compare) · [One with LiDAR](https://bestrobotmower.co/new-robot-mowers-2027?shop=us&lawn_m2=464.5152&min_slope_pct=20&max_price_local=1000&navigation=LiDAR&utm_source=github&utm_medium=dataset&utm_campaign=ces27us&utm_content=lawn-fit#compare)

For the same exercise in summer, enter 2,100 m², a 75% slope and 4,800 in local currency. [Two RTK models fit in Australia](https://bestrobotmower.co/au/summer-deals?lawn_m2=2100&min_slope_pct=75&max_price_local=4800&navigation=RTK&utm_source=github&utm_medium=dataset&utm_campaign=summer27au&utm_content=lawn-fit#compare) and [one fits in New Zealand](https://bestrobotmower.co/nz/best-robot-mower-new-zealand-2027?lawn_m2=2100&min_slope_pct=75&max_price_local=4800&navigation=RTK&utm_source=github&utm_medium=dataset&utm_campaign=summer27nz&utm_content=lawn-fit#compare). Check the separate slope limit at the lawn edge.

The [ten-market file](data/mower-lawn-fit-2026-12-30.csv) has 119 model and market pairs with stock at the stores we checked. The comparison covers a selection of stores. The full catalog includes additional sellers. Prices exclude delivery and checkout codes. Filter by market before comparing prices. To repeat the US calculation, multiply square feet by 0.09290304. A 20% grade is a rise of 2 feet over 10 horizontal feet.

On 30 December we corrected the US iGarden R55 price to $1,199. From 14 to 29 December our reader took the $899 R35 price from the shared product page. We withdrew those R55 readings. The earlier R55 prices are unknown.

## Can a GOKO M6 mow 3,000 m² on one charge?

Only the dual pack reaches 3,000 m² on paper. GOKO measured up to 2,000 m² on a single battery and 4,000 m² on two in Efficient Mode at 25°C on mostly flat grass with few obstacles. A hilly section may take longer. If a recharge fits your schedule, the cheaper pack may be enough.

- [Australia](https://bestrobotmower.co/au/goko-m6-awd?utm_source=github&utm_medium=dataset&utm_campaign=summer27au&utm_content=packs-dec29) costs A$3,999 for one battery or A$4,299 for two.
- [New Zealand](https://bestrobotmower.co/nz?model=goko-m6-awd&utm_source=github&utm_medium=dataset&utm_campaign=summer27nz&utm_content=packs-dec29) costs NZ$4,799 for one battery or NZ$5,199 for two.

GOKO showed both packs in stock on 29 December 2026 with delivery expected in mid-January 2027. The links show the single pack. Choose your battery at the store and check delivery before paying.

[Read the illustrated guide](https://founden-bot.github.io/robot-lawn-mower-2027-dataset/wire-free-mower-guide.pdf) · [Download all four options](data/m6-battery-options-2026-12-29.csv)

The CSV gives the minimum number of full charges for 3,000 m², including the first one. Divide 3,000 by the rated area per charge and round up. The full lawn rating in the larger dataset allows for recharging.

## Australia and New Zealand in summer

We found 9 automatic mowers priced in Australian dollars and 8 in New Zealand dollars. The Australian Luba 3 AWD 3000 was A$4,599. Our [summer guide](AUSTRALIA-NZ-SUMMER-2026-2027.md) works through a 2,100 m² lawn with a 75% bank and a budget of 4,800 in each currency.

- [Open the Australian matches](https://bestrobotmower.co/au/summer-deals?lawn_m2=2100&min_slope_pct=75&max_price_local=4800&navigation=RTK&utm_source=github&utm_medium=dataset&utm_campaign=summer27au) or [the New Zealand match](https://bestrobotmower.co/nz/best-robot-mower-new-zealand-2027?lawn_m2=2100&min_slope_pct=75&max_price_local=4800&navigation=RTK&utm_source=github&utm_medium=dataset&utm_campaign=summer27nz).
- [Download both markets](data/au-nz-summer-2026-27-prices.csv). Use `market` and `slug` together. The former AUD-only price column is now `price_local` with `currency`.
- [Check Australian cutting heights](AU-BUFFALO-KIKUYU-2027.md) or [compare New Zealand slope limits](NZ-STEEP-SECTIONS-2027.md).

## Before CES 2027

Two local checkout examples for mowers with LiDAR and cameras, before delivery and taxes where applicable.

- United States on 28 December. [LUBA mini 2 AWD 1500](https://bestrobotmower.co/mowers/mammotion-luba-mini-2-awd?utm_source=github&utm_medium=dataset&utm_campaign=ces27us&utm_content=packs-dec29) fell from US$1,699 to US$1,649 with `MAMMOTIONUS50` for new customers.
- Canada on 29 December. [MOVA LiDAX Ultra 1000](https://bestrobotmower.co/ca/mova-lidax-ultra-1000?utm_source=github&utm_medium=dataset&utm_campaign=ces27ca&utm_content=packs-dec29) fell from C$1,186 to C$1,171 with `CJ15OFF`.

Confirm the discount in your cart. Neither code applies to the Australian or New Zealand prices.

[Compare the 2027 announcements](https://bestrobotmower.co/new-robot-mowers-2027?utm_source=github&utm_medium=dataset&utm_campaign=ces27) for release timing, the countries taking preorders and in-stock US alternatives. The Mammotion LUBA 4 AWD 3000F was listed for preorder in the UK at £2,399 and in Germany, France and the Netherlands at €2,799. Mammotion has yet to announce US availability. On the announced row, `release_year` refers to the announcement year.

[RTK or LiDAR for a lawn with trees?](RTK-VS-LIDAR-2027.md) · [US price medians by navigation](BENCHMARK-2027-RTK-VS-LIDAR.md) · [Underlying rows](data/rtk-vs-lidar-canopy-2027.csv)

## Files and freshness

- [Catalog JSON](data/mowers-2027.json) and [catalog CSV](data/mowers-2027.csv) include coverage, slope, navigation, deck specifications and source URLs. The catalog uses US prices where available. Check `price_as_of`, `price_is_live` and `in_stock` separately. A blank stock flag means unknown.
- [Earlier regional price archive](data/regional-prices-dec-2026.csv) preserves the observations on the dates in the file. The summer files above supersede it for Australia and New Zealand.
- Current comparisons for [Canada](https://bestrobotmower.co/ca), [Britain](https://bestrobotmower.co/uk), [Germany](https://bestrobotmower.co/de), [France](https://bestrobotmower.co/fr) and [the Netherlands](https://bestrobotmower.co/nl).
- [Live JSON](https://bestrobotmower.co/api/dataset/mowers.json) · [Live CSV](https://bestrobotmower.co/api/dataset/mowers.csv) · [Price history](https://bestrobotmower.co/api/dataset/price-history.csv)

## Query the data from an assistant

Use `get_regional_in_stock_mowers` with `market` set to `au` or `nz`. Try `lawn_m2` 2100, `min_slope_pct` 75, `max_price_local` 4800 and `navigation` set to `RTK`. Open `deals_url` to change those measurements. The same tool supports `uk`, `de`, `fr`, `nl` and `ca`.

For US listings, call `compare_robot_mower_releases` with `market` set to `us`, `lawn_m2` 464.5152, `min_slope_pct` 20 and `max_price_local` 1000. Open `stock_url` for all matching mowers. Use `list_robot_mower_deals` for price drops and checkout code eligibility, or `compare_robot_mowers` for a head-to-head comparison.

[Assistant guide](https://bestrobotmower.co/assistants) · [Tool list](https://bestrobotmower.co/.well-known/mcp/server-card.json) · [OpenAPI](https://bestrobotmower.co/openapi.json) · [Site overview](https://bestrobotmower.co/llms.txt)

```json
{
  "mcpServers": {
    "bestrobotmower": {
      "type": "streamable-http",
      "url": "https://bestrobotmower.co/api/mcp"
    }
  }
}
```

## Check your own ground by address (free, no account)
- **[Measure my lawn](https://bestrobotmower.co/measure-my-lawn?utm_source=github&utm_medium=readme&utm_campaign=address-tools)**: outline the grass on an aerial photo and read its size, its steepest slope from public laser surveys, and the mowers rated for both. United States, Canada, UK, Australia, New Zealand, Netherlands, France, Austria, Switzerland and parts of Germany and Belgium.
- **[Will a robot clear my driveway?](https://bestrobotmower.co/robot-snow-blowers?utm_source=github&utm_medium=readme&utm_campaign=address-tools)**: driveway size and slope, normal snowfall there, and hours per storm for a snow robot (US; [Canada](https://bestrobotmower.co/ca/robot-snow-blowers?utm_source=github&utm_medium=readme&utm_campaign=address-tools)).
- **[New robot mowers for 2027](https://bestrobotmower.co/new-robot-mowers-2027?utm_source=github&utm_medium=readme&utm_campaign=address-tools)**: which announced models can be sold in the United States under the FCC rule, and the closest one in stock now.
- **[Remote control mowers for steep hills](https://bestrobotmower.co/remote-control-lawn-mowers?utm_source=github&utm_medium=readme&utm_campaign=address-tools)**: slope ratings and prices in one table, with a hill checker.

## UK sports pitches, golf courses, schools and parks (Dec 2026, GBP before VAT)
- **[UK large-turf guide (`UK-SPORTS-TURF-2027.md`)](./UK-SPORTS-TURF-2027.md)**: robot mowers that each keep about half a hectare to almost nine, with the maker's area, cut, slope and published UK price, the dealers who service them, and the grants that pay towards one.
- **[CSV (`data/uk-large-turf-robot-mowers.csv`)](./data/uk-large-turf-robot-mowers.csv)**
- Work out your own ground: [machines, purchase, lease and running cost](https://bestrobotmower.co/uk/commercial-robot-mowers?utm_source=github&utm_medium=readme&utm_campaign=uk-large-turf) | [grants](https://bestrobotmower.co/uk/commercial-robot-mowers/grants?utm_source=github&utm_medium=readme&utm_campaign=uk-large-turf)

## US sports fields, golf courses, schools and parks (Dec 2026, USD before sales tax)
- **[US large-turf guide (`US-SPORTS-TURF-2027.md`)](./US-SPORTS-TURF-2027.md)**: 16 robot mowers that each keep 1.5 to 20 acres, with the maker's area, cut, slope and the published US price, and the dealers who service them.
- **[CSV (`data/us-large-turf-robot-mowers.csv`)](./data/us-large-turf-robot-mowers.csv)**
- Work out your own acres: [machines and cost](https://bestrobotmower.co/commercial/sports-fields-golf-courses?utm_source=github&utm_medium=readme&utm_campaign=us-large-turf)

## Price and performance benchmarks (GitHub Pages)

Earlier CC BY 4.0 benchmark snapshots covering Australia and New Zealand summer buying, the UK, Germany, France, the Netherlands, and the US season:
- Index: https://founden-bot.github.io/robot-lawn-mower-2027-dataset/benchmarks/
- JSON manifest: `docs/benchmarks/benchmarks.json`

## Citation

> BestRobotMower.co (2026). *2027 Wire-Free Robot Lawn Mower Specs, Slope Ratings & Regional Price Dataset* [Dataset]. Creative Commons Attribution 4.0 International (CC BY 4.0). https://bestrobotmower.co/dataset (DOI: 10.5281/zenodo.24970954)
