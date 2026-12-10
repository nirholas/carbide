# Carbide: car listing aggregator with sold-price comps

Carbide is a zero-dependency Node.js car listing aggregator that merges 10 sources into one deduplicated corpus and prices every car against real completed auction sales, queried through a local JSON API and a single-page web UI.

<!-- three.ws:badges -->
[![GitHub stars](https://img.shields.io/github/stars/nirholas/carbide?style=flat&logo=github)](https://github.com/nirholas/carbide/stargazers) [![Last commit](https://img.shields.io/github/last-commit/nirholas/carbide?style=flat)](https://github.com/nirholas/carbide/commits) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat)](https://github.com/nirholas/carbide/pulls) [![AI agent friendly](https://img.shields.io/badge/AI%20agents-AGENTS.md%20%2B%20llms.txt-6d5dfc?style=flat)](https://github.com/nirholas/carbide/blob/HEAD/AGENTS.md)
<!-- /three.ws:badges -->

**2,118 listings across 10 sources, deduped to 2,086 unique cars, plus 169 verified sold records.** The corpus is a committed snapshot in `data/`, not a live feed.

## Quick start

```bash
git clone https://github.com/nirholas/carbide
cd carbide
npm start          # dev server and JSON API on http://localhost:4173 (override with PORT)
npm run build      # static site into dist/, deployable on any static host
```

No `npm install` is needed: there are no runtime dependencies and no bundler. `package.json` requires Node `^22.20.0 || >=24.5.0`. The collectors in `scraper/` are the only code that needs a package, and it is `playwright`, installed separately.

Ask what a BMW i8 really sells for:

```bash
curl "http://localhost:4173/api/comps?model=i8"
# {"n":48,"median":64444,"low":38000,"high":86000,"recent":[...]}

curl "http://localhost:4173/api/search?model=i8&hideOutliers=1&sort=price&limit=5"
```

---


## What this does that AutoTempest does not

AutoTempest's own footer states it: *"We aggregate millions of listings… We also generate
comparison links for the remaining large sites we don't yet have partnerships with."*

They truly aggregate 8 partner sources. For **Autotrader, CarGurus, Craigslist and Facebook
Marketplace** (four of the largest) they render an "Open Results" button that bounces you to the
other site. That is the gap.

| | AutoTempest | Carbide |
|---|---|---|
| Sold prices | none | **169 verified auction sales, shown inline** |
| Autotrader | link-out only | reachable via TLS impersonation (see below) |
| CarGurus | link-out only | **aggregated** |
| Deal rating | CarGurus' rating, passed through | computed against same model + year cohort |
| Salvage detection | none | **automatic outlier flag** |
| Cross-source dedupe | "+2 sites" | same, plus keeps the cheapest URL |
| Undominated filter | none | **hides cars beaten on year, miles and price at once** |

### The differentiator, concretely

Search the i8 and the panel reads: **48 completed auction sales, median $64,444, range
$38,000 to $86,000.** Underneath, the cheapest listing asks $34,394. That juxtaposition, ask against
what buyers actually paid, is the number no aggregator surfaces, and it is the whole product
thesis.

---

## Architecture

```
server.mjs          node:http only, no framework
  /api/facets       makes, models, sources, counts
  /api/search       filters, cross-source merge, cohort deal rating, undominated
  /api/comps        sold comps for a model, narrowed to ±3 model years
public/index.html   single-file frontend, no build step
data/listings.json  normalized corpus
data/sold.json      verified auction results
```

Everything derived (cohort medians, outlier flags, deal ratings, sold index) is computed once at
boot, so search is a filter over memory.

### Intelligence built in

- **Cohort deal rating.** Each car is scored against the median of its own `model + 2-year band`,
  not the whole market. A cheap Macan is not a good deal because Macans are cheap.
- **Salvage outlier flag.** A car below 62% of its model's first quartile is flagged *Verify title*.
  This rule was derived by hand-checking three exotics: two carried salvage titles, and one
  advertised "Clean Title" while the seller disclosed *"As Is, Cash Only, Airbags Deployed, Key
  Missing."* It correctly flags the $100,099 McLaren 650S and leaves legitimate cars alone.
- **Cross-source merge.** Same model, year and exact mileage within 3% on price is one car. Shown
  once, cheapest URL kept, other sources listed as "+N sites".
- **Undominated filter.** With cheapest, newest and lowest-mileage in conflict, the only honest
  shortlist is the Pareto frontier: cars nothing else beats on all three.
- **Auctions segregated.** Cars & Bids rows are live bids, labelled *Bid, not ask*, and excludable.

## The two halves

A header switch moves between them, and the sidebar adapts rather than showing dead controls.

**For sale** is the AutoTempest half: 10 aggregated sources, cross-source dedupe, cohort deal
rating, salvage flag, undominated filter.

**Sold at auction** is the BringATrailer half: browse every completed sale with its own filters and
sorts, above a chart of the median sale price per month. The i8 archive draws a real 34-month curve
from Feb 2020 to Apr 2026.

Two decisions that keep that chart honest:

- **Months with no sale are skipped, not interpolated,** and the x axis is real time rather than
  evenly spaced samples. Spacing the points evenly would invent a steady cadence that does not
  exist and would distort every slope on the chart.
- **Each point is a monthly median, not a single sale,** and hovering gives the count behind it.
  A month with one sale and a month with nine look identical otherwise.

Mileage is missing on 115 of the 169 sold records. BaT encodes it in the listing title
(`16k-Mile 2019 BMW i8`), so parsing that lifts coverage to 60% on the i8, and the UI states the
coverage instead of implying the median is mileage-adjusted.

---

## Getting more data in

`scraper/` holds the collectors (they import `playwright`, which is not in `package.json`, so run `npm install playwright` first):

| File | Does |
|---|---|
| `run.mjs` | AutoTempest per model+sort, plus CarMax JSON-LD |
| `hunt.mjs` | Multi-marque sweep |
| `bat.mjs` | BringATrailer sold prices |
| `probe.mjs` | **Reachability prober. Re-run it regularly, defenses change without notice** |

Re-run any of them, then regenerate `data/` and restart.

### Reachability, tested 7 Sep 2026

Access is **not** a browser-versus-fetch question. It is a TLS fingerprint question, and getting
this backwards is why Autotrader looked impossible for most of this project.

| Site | Plain fetch | Real Chromium | `curl_cffi` | Profile |
|---|---|---|---|---|
| Autotrader | 403 | 403 | **200** | `chrome124` |
| Carfax | 403 | 403 | **200** | `chrome124` |
| Hemmings | 403 | 403 | **200** | `safari17_0` |
| AutoNation | 403 | 403 | **200** | `safari17_0` |
| Cars.com | 200 | **403** | **200** | `safari17_0` |
| Carvana, TrueCar | 403 | 403 | 403 | via AutoTempest |

**The impersonation profile is per-site.** Chrome opens Autotrader; its neighbours want Safari. A
single hardcoded profile loses half the sources. Try profiles per host and cache the winner.

Autotrader and Carfax are **access-solved, extraction-unsolved**: they serve the page but carry no
`ld+json` and no `__PRELOADED_STATE__`. Note also that round numbers on those pages
(`$10,000`, `$20,000`) are **filter dropdown values, not listings**.

---

## Traps already paid for

Every one produced *plausible-looking wrong data*, which is far worse than an error.

- `innerText` returns `""` on unrendered nodes. Use `textContent`. Cost four failed extractors.
- Sold and live auction cards are structurally different; one extractor silently returns zero.
- Never pair by page-wide regex. It gave every car in a model line the same price.
- Read prices from a specific element. A loose scan produced a *"2026 911 Targa 4 GTS, $25,476"*
  against real comparables of $185,069.
- Model-aware price floors, not a flat one. A flat $8k floor missed that $25,476 case.
- Filter JSON-LD by brand: CarMax's "similar vehicles" put a Mercedes in a Porsche dataset.
- Filter non-vehicle lots: a *"BMW i8 Full-Scale Display Model"* sold for $2,700 and parsed as a car.
- `Buffer` must not pass through `JSON.stringify` in the static file handler, or the browser renders
  `{"type":"Buffer","data":[...]}` literally. That bug is in this repo's history.
- AutoTempest sitecodes are not a stable contract. An unmapped code (`cmp`) reached the UI as a
  raw label, and three others were mislabeled outright. Resolve the source from the destination
  URL host instead; the sitecode is a fallback. This corrected the source counts and revealed
  PrivateAuto and Sotheby's Motorsport, which had been hiding under wrong labels.
- A class selector outranks the user-agent `[hidden]` rule. `.tg{display:flex}` meant
  `el.hidden = true` did nothing, and the controls stayed visible. Restate `display:none` at
  class specificity.
- `preserveAspectRatio="none"` scales x and y by different factors, so every `<circle>` renders
  as an oval. Put the intended aspect ratio in the viewBox and let it scale uniformly.
- Sale dates are `MM/DD/YYYY`, which sorts wrong as a string. Bucket on `YYYY-MM`.
- **After any extractor change, assert distinct-price count is near record count.** `19 records,
  1 distinct price` is the signature of a mispairing bug and is otherwise invisible.

---

## Next

1. **eBay Browse API**: free, documented, real-time, covers Motors. Needs only a developer key.
   Highest value per hour of work remaining.
2. **Autotrader and Carfax extractors** now that access is solved.
3. **NMVTIS title verification** (~$10/report via an approved provider) on shortlisted cars only,
   pre-filtered by the free outlier flag. Yields a *verified clean title* badge nobody else has.
4. **Daily snapshots** for days-on-market and price drops. Cannot be backfilled, so start early.
5. Swap the hand-rolled fetch loops for `curl_cffi` + `Scrapling`, and dedupe with `splink`.

Respect `robots.txt`, rate limit, prefer documented APIs, and keep the free NHTSA layer
(vPIC decode, recalls with the `parkIt` flag) doing as much enrichment as it can.

## FAQ

### What is Carbide?
A prototype car aggregator in the style of AutoTempest, with the sold-price view of BringATrailer. It merges listings from 10 sources, removes duplicates across sources, and shows what comparable cars actually sold for next to the asking price.

### Which sources does it aggregate?
Cars.com, CarGurus, Carvana, TrueCar, Cars & Bids, CarMax, eBay Motors, Hemmings, PrivateAuto and Sotheby's Motorsport. The sold prices come from completed BringATrailer auctions.

### Is the data live?
No. `data/listings.json` and `data/sold.json` are snapshots produced by the scripts in `scraper/`. Re-run a collector, regenerate `data/`, and restart the server to refresh them.

### How does it rate a deal?
Each car is compared with the median of its own model and 2-year band, not the whole market. A price below 62% of the model's first quartile is flagged "Verify title", since that usually means a salvage title.

### How are duplicate listings handled?
The same model, year and exact mileage with prices within 3% is treated as one car. It is shown once, with the cheapest URL kept and the other sources listed as "+N sites".

### Does it need a server to deploy?
No. `npm run build` copies the page, `engine.mjs` and the two data files into `dist/`. The same query engine runs in the browser, so any static host works.

### What does the JSON API expose?
`/api/facets`, `/api/search`, `/api/comps`, `/api/sold` and `/api/sold-facets`, all GET and all JSON. The same endpoints are documented for Claude Code in the `car-price-comps` skill under `plugins/carbide/`.

### Can I use it with Claude Code?
Yes. `.claude-plugin/marketplace.json` publishes the `carbide` plugin, which carries the `car-price-comps` skill for pricing a used car against sold comps.

### What license is it under?
MIT, see `LICENSE`.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/carbide&type=Date)](https://www.star-history.com/#nirholas/carbide&Date)

<!-- three.ws:growth -->
## Support the project

If carbide saves you time, **[star it on GitHub](https://github.com/nirholas/carbide)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=carbide%3A%20Car%20listing%20aggregator%20across%2010%20sources%2C%20priced%20against%20real%20sold%20comps&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fcarbide) · [Share on Bluesky](https://bsky.app/intent/compose?text=carbide%3A%20Car%20listing%20aggregator%20across%2010%20sources%2C%20priced%20against%20real%20sold%20comps%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fcarbide) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fcarbide) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fcarbide&t=carbide%3A%20Car%20listing%20aggregator%20across%2010%20sources%2C%20priced%20against%20real%20sold%20comps) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fcarbide&title=carbide%3A%20Car%20listing%20aggregator%20across%2010%20sources%2C%20priced%20against%20real%20sold%20comps)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/carbide` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/carbide/issues) or [start a discussion](https://github.com/nirholas/carbide/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/carbide)](https://github.com/nirholas/carbide/graphs/contributors)

<!-- /three.ws:growth -->
