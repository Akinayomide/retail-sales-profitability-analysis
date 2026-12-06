# Retail Sales & Promotion Profitability Analysis

## Table of Contents
1. [Overview](#overview)
2. [The Business Question](#the-business-question)
3. [Project Objectives](#project-objectives)
4. [Tools & Approach](#tools--approach)
5. [What the Numbers Revealed](#what-the-numbers-revealed)
6. [Recommendations](#recommendations)
7. [Dashboard Preview](#dashboard-preview)


## Overview
**€1.22 million in net sales. €197K in contribution profit. But not every promotion helped earn it.**

This project looks at what happens when you stop judging retail promotions by how much they sell and start asking how much they actually contribute.

## The Business Question
A successful promotion can bring in more customers, move more units and generate impressive revenue. But after discounts, returns, product costs and campaign spending, how much of that revenue is actually left?

That question sits at the centre of this analysis.

Using retail data covering three European holiday seasons, I examined four promotional campaigns to understand why some generated healthy returns while others struggled to break even.

## Project Objectives
The objective was to evaluate promotional performance and develop an interactive report to support more informed retail decisions.

Specifically, the analysis focused on three connected questions::
- Are the biggest sales campaigns also the most profitable?
- At what point does selling more through discounts stop paying off?
- Which products, campaigns and markets are helping or hurting profitability?

## Tools & Approach
Tools: Power BI, Power Query, DAX and ZoomCharts Drill Down PRO visuals.

I used a relational data model linking sales transactions to campaign, product, date and location information.

To measure performance, I focused on contribution profit rather than revenue alone. This meant accounting for net sales after refunds and discounts, then deducting product costs, fulfilment costs, payment fees, return-handling costs and allocated campaign spending.

The report combines interactive comparisons, a revenue-to-profit waterfall, discount-band analysis, profitability heatmaps and product-level drill-downs.

## What the Numbers Revealed
**1. Black Friday sold plenty. Profit told a different story.**

Black Friday generated €183.86K in net sales but finished with a €28.79K contribution loss.

Christmas performed differently: €203.16K in net sales and €49.44K in contribution profit.

The contrast is important. Both campaigns generated substantial revenue, but their financial outcomes were far apart. Revenue alone would not have revealed that difference.

**2. Selling more at a discount wasn't always worth it.**

The 10–19% discount band recorded roughly 1,670 net units sold and contributed €23.43K in profit.

Meanwhile, the 40%+ discount band still moved around 1,290 net units but recorded a €9.31K loss.

Across the three seasons, discount bands above 20% were loss-making in aggregate. The 30–39% band had the largest contribution loss, at approximately €18.88K.

This doesn't mean every deep discount is a bad decision. It means higher volume needs to be weighed against what the business keeps from each sale.

**3. Electronics brought in revenue, but struggled to retain profit.**

Electronics generated approximately €648.91K in net sales, yet its contribution margin was only 1.14%.

The campaign breakdown revealed an even more interesting pattern: Electronics was profitable outside promotional campaigns but recorded contribution losses across all four promotions.

Laptops were a particularly clear example, generating approximately €37.96K in contribution profit outside campaigns, compared with significant losses during Black Friday and Cyber Monday.

It's a reminder that a category can look strong on a sales chart while remaining financially vulnerable.

## Recommendations
**1. Revisit the Black Friday offer before repeating it.**
Break down the loss by product, discount level and associated costs. The objective shouldn't simply be to sell more next time, but to understand what needs to change for the campaign to contribute positively.

**2. Stop treating discount-driven volume as the main measure of success.**
Use contribution profit and margin alongside units sold when evaluating discount bands. Deep discounts may still have a purpose, but their financial impact should be clear.

**3. Put Electronics promotions under closer review.**
The gap between regular and promotional profitability deserves attention, particularly for laptops. Product-specific discount limits and cost reviews would be worth testing rather than applying the same promotional approach across the category.

**4. Make the product–campaign combination part of campaign planning.**
A promotion that works for one product may lose money on another. Historical contribution performance provides a better starting point for deciding what to promote, where and how aggressively.\

## Dashboard Preview

The report follows one question into the next:

**Page 1 — The Promotion Profitability Paradox**

When Higher Sales Deliver Lower Returns

Where does the money go?

A campaign-level view of net sales versus contribution profit, with an interactive waterfall that traces how gross sales become a contribution profit or loss.

![Promotion Profitability Paradox](dashboard-images/Sales%20Profitability%20Challenge_page-0001.jpg)

**Page 2 — The Discount Dilemma**

When More Units Sold Don't Mean More Profit

Are extra sales worth the discount?

A closer look at the relationship between discount levels, sales volume and profitability, including how the same discount bands perform across different campaigns.

![The Discount Dilemma](dashboard-images/Sales%20Profitability%20Challenge_page-0002.jpg)

**Page 3 — Beyond Revenue**

Where Products and Markets Make or Lose Money

What's hiding behind the sales totals?

An exploration of category margins, product–campaign profitability and the markets and sales channels where financial performance changes.

![Beyond Revenue](dashboard-images/Sales%20Profitability%20Challenge_page-0003.jpg)
