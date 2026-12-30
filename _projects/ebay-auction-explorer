---
layout: page
title: eBay Auction Explorer
description: A Tableau dashboard showing how opening bids shape Cartier watch auctions
img: assets/img/ebay-auction-dashboard.png
importance: 1
category: data
---

<!-- This wrapper stops the site's math plugin from reading dollar amounts as equations. -->
<div class="mathjax_ignore" markdown="1">

**Role:** Data preparation, visualization design, dashboard build, and analysis (solo project)<br>
**Timeline:** September–November 2026, information visualization coursework<br>
**Tools:** Tableau, Google Sheets, WebAIM Contrast Checker<br>
**Data:** 135 eBay auctions of Cartier watches, from a public dataset

I built an interactive Tableau dashboard that helps eBay resellers choose an opening bid and auction length, based on 135 past Cartier watch auctions. Each tenfold increase in the opening bid went with about 27% fewer bids. What seems to put bidders off is a start that is high for that particular watch, not a high dollar amount.

<img src="{{ '/assets/img/ebay-auction-dashboard.png' | relative_url }}" alt="Tableau dashboard with auction length and opening bid filters, a scatterplot of opening bid against number of bids in three price tiers, a box plot of final price by opening bid range, and a scatterplot of opening bid as a percentage of final price" style="width: 100%; height: auto;" />

_The final dashboard. The two filters at the top control the charts below, and each dot is one auction._

---

## The problem

Opening bid and auction length are two of the few things an eBay seller controls, and many sellers set them by habit. A low start may attract bidders but risks a cheap sale. A high start protects the item's value but may scare buyers away.

Resellers are practical decision-makers, not analysts, so I wanted them to explore past auctions like their own without reading a statistical model. The dashboard answers three questions:

1. How does the opening bid relate to the number of bids?
2. Do auctions that open low end higher or lower than those that open high?
3. Does auction length change either pattern?

---

## Process

### 1. Preparing the data

The raw data came as three files (3-, 5- and 7-day auctions) with one row per bid. I combined them into one table with one row per auction, then added a bid count and the opening bid as a share of the final price.

Two quirks in the data changed my plan:

- **"Bid" is not the listed price.** Some later bids were lower than earlier ones. eBay bids automatically up to each buyer's limit, so the column records the most a bidder would pay. I dropped my plan to measure how fast bids climbed.
- **Times are days since the auction opened.** With no calendar date or hour, I could not study the best time to list, so I dropped that question too.

### 2. Designing the dashboard

I started with four charts, critiqued the wireframe with an AI assistant, and kept the suggestions that served the seller's questions. The most useful catch was a circular chart: it plotted price ratio (final price ÷ opening bid) against opening bid, so one axis was partly built from the other. I replaced it with final price.

<img src="{{ '/assets/img/ebay-auction-wireframes.png' | relative_url }}" alt="Two grayscale dashboard wireframes side by side, each with four chart areas; the second replaces the price ratio chart with final price by opening bid range" style="width: 100%; height: auto;" />

_First wireframe (left) and the revision after critique (right)._

The key decisions in the final version:

- **Auction length became a filter.** It began as its own chart. As a filter, it shows how length affects every other pattern in place.
- **Log scales.** About 90% of auctions opened at $500 or less, so a linear axis crushed them into one corner.
- **Three price tiers, side by side.** Splitting the scatterplot by final price tests whether a pattern holds for both cheap and expensive watches.
- **Box plots with every auction shown.** An average would hide the spread, which is the seller's risk. Groups with fewer than five auctions show dots only, so small samples do not look more reliable than they are.
- **Repeatable jitter.** Many auctions open at exactly $1, $10 or $100. I offset overlapping dots using the auction ID, so they separate but never move between views.
- **Accessible color.** The teal dots have 3.38:1 contrast, above the 3:1 WCAG minimum for chart marks. The dark gray I checked reaches 12.63:1.

---

## What I found

### Higher opening bids go with fewer bids

The trend slopes down in all three price tiers. In the middle tier, each tenfold increase in opening bid goes with about 30% fewer bids (R² = 0.28, p &lt; 0.001).

### What matters is the bid relative to the watch

Filtering revealed a twist. Among expensive watches, opening anywhere from $1 to $100 made little difference to bidding. Between $100 and $1,500, higher starts drew clearly fewer bids (R² = 0.30, p = 0.01).

That suggested sellers should think in proportions: $100 is trivial for a $3,000 watch but half the value of a $200 one. I added a second scatterplot of opening bid as a percentage of final price, and the slopes came out similar across all three tiers.

### More bidding does not clearly mean a higher price

| Opening bid | Auctions | Median bids | Median final price |
| :---------- | -------: | ----------: | -----------------: |
| $1 or less  |       40 |        21.5 |               $630 |
| $1–50       |       22 |        12.5 |               $242 |
| $50–100     |       19 |          14 |               $407 |
| $100–250    |       22 |          10 |               $428 |
| $250–500    |       18 |          12 |               $980 |
| $500+       |       14 |         5.5 |             $1,728 |

Starts of $1 or less drew the most bids and beat every other group up to $250 on price. But 17 of those 40 watches sold in the top price tier, against 2 of 22 in the $1–50 group. Sellers may simply list better watches at $1.

### What a seller can do with this

- **Want competition?** Start low and accept a less predictable price.
- **Want a guaranteed minimum?** Start higher and expect fewer bids.
- **Unsure about length?** The patterns are clearest in 7-day auctions, but 38 shorter auctions are too few to say which length is best.

---

## Limits

These are associations, not causes. The data has no measure of a watch's value apart from its final price, which bidding itself influences. The percentage view therefore supports my explanation but cannot prove it.

## Next steps

- Add watch model or an independent value estimate, to separate the effect of the opening bid from the quality of the watch
- Collect more 3- and 5-day auctions, to test auction length properly
- Put the two scatterplots in one spot with a toggle between dollars and percentage
- Try a ranked table that scores each auction on several measures at once, inspired by the [LineUp](https://pmc.ncbi.nlm.nih.gov/articles/PMC4198697/) visualization research I reviewed for this project

_Data: [eBay auction datasets from Modeling Online Auctions](https://www.modelingonlineauctions.com/datasets)._

</div>
