# Barchart API pricing: why $500/month is only the floor, what exchange fees add, and which cheaper plan fits your project (full plan comparison)

Barchart OnDemand starts at **$500 a month**, and that is the only monthly figure the company publishes anywhere. Everything else comes out of a sales conversation, because Barchart builds custom packages sized small, medium, large or enterprise, and exchange fees land on top of whatever you negotiate.

So the number you see quoted in forums is a floor, not a price. Below: where it comes from, how much the exchange schedule can add, what the API actually returns, and which cheaper plan covers the projects that don't need Barchart's futures and grain depth. The plan table for MarketData.app comes first, since most people searching this term are building US equity or options products rather than running a commodity desk.

> **Quick pick:** MarketData.app's Quant plan is **$125/month** with 10,000 API credits per minute, unlimited historical candles, real-time OPRA options for non-professional users, and no exchange licensing fees. It comes with a 30-day free trial.
> 👉 [Open the Quant plan](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## Full plan comparison: MarketData.app

| Plan | What you get | Price | Billing | Get started |
| --- | --- | --- | --- | --- |
| Entry | 10,000 daily API credits, 5 years of history, real-time stock data, 15-minute delayed options, Sheets add-on | Listed on the pricing page | Monthly | [Check the entry plan](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| Trader | 100,000 daily API credits, real-time options, no limit on historical data, 100,000 Sheets formulas | Listed on the pricing page | Monthly | [Check the Trader plan](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| Quant | 10,000 API credits per minute, unlimited Sheets formulas, internal-use licence, real-time data | **$125/month** | Monthly, no annual option | [Start Quant](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| Prime | 100,000 API credits per minute, commercial use and display licence, no exchange licensing or per-user fees | **$250/month** | Monthly, no annual option | [Start Prime](https://www.marketdata.app/marketdata/aff/go/frvpsa) |

Three details from the pricing page worth reading before you pick a row. Stock quotes pulled through the API are listed as 15-minute delayed for non-professional users on the paid plans, while real-time midpoint prices (SmartMid) are available in Sheets and through the API with no exchange entitlement required. Real-time OPRA options chain data starts at the Trader tier. And high-volume billing is month to month only: MarketData.app does not offer annual billing on Quant or Prime.

## Where the $500 figure comes from, and how much to trust it

Barchart's help centre keeps a standard reply titled "API Inquiry Response" that reads, in full, "Barchart OnDemand API's start at $500/month." That article has been online since at least 2021, which makes it five years old and still the only public number Barchart has ever attached to the product. Treat it as the floor you ask about, not a quote you can put in a budget.

The catalogue itself has no rate card. Every API page carries a "Contact Us to Get Access" form, and Barchart sorts buyers into small, medium, large and enterprise packages. Coverage, latency, call volume and redistribution rights all get settled in that conversation, which is why two companies can both be "Barchart customers" and pay wildly different amounts.

There is no self-serve free tier. Barchart shut down its old free APIs several years ago, and evaluation access now arrives as a trial key you request from sales.

The same help article points cost-sensitive buyers at Barchart for Excel, the spreadsheet add-in that delivers real-time data, unlimited history, fundamentals, technicals and equity options inside Excel. The help text prices it at $69.95/month; the current product page lists **$89.95/month** after a free trial. Handy for an analyst who lives in a spreadsheet, useless for anything programmatic.

## The part the $500 number hides

Exchange and redistribution fees are billed separately, and Barchart publishes them on its Exchange Fees page. A sample of what sits there:

| Feed | Published fee |
| --- | --- |
| NASDAQ, real-time | $1,000/month |
| NASDAQ, external redistribution | $250/month |
| AMEX last sale, indirect access, real-time | $750/month |
| Cboe BZX Top (BATS), real-time | $2,500/month |
| CME, CBOT, COMEX, NYMEX, real-time | $29,280/year |
| ICE U.S. and ICE Europe, real-time | $30,000/year |

These are examples pulled from the schedule rather than a quote for your case, and the page is the authority for anything current. The arithmetic is still worth doing. A US equities build on NASDAQ real-time with redistribution rights is $500 plus $1,000 plus $250 a month before the package tier you agreed to, so roughly $1,750/month. Add CME data for a futures product and the annual $29,280 works out to about $2,440/month more. First-year cost for a multi-asset real-time feed routinely runs several times the advertised starting point.

Fees attach per exchange and per access type, and they don't care that you're a one-person shop. That's the structural difference between Barchart and the self-serve providers further down: Barchart passes through exchange entitlements, and the pass-through is the expensive part.

## What a Barchart subscription actually returns

The coverage is genuinely broad, which is the argument for paying up. OnDemand is a REST service returning JSON (XML and CSV in places), authenticated with a single `apikey` query parameter, with official clients for Java, JavaScript, PHP, Python and MATLAB. The endpoints that matter in practice:

- `getQuote` for real-time, delayed or end-of-day prices across stocks, indexes, mutual funds, ETFs, futures, forex and crypto
- `getHistory` for tick, minute-bar and end-of-day history on the same asset classes
- `getEquityOptions` for strikes, closes, expirations, volume and volatility, plus `getEquityOptionsOverviewHistory` for IV rank, IV percentile and put/call ratios
- `getFuturesOptions`, `getFuturesSpreads`, `getFuturesSpecifications` and `getFuturesExpirations`, alongside grain bids and USDA grain prices
- `getNews` filtered by source, category, sub-category or keyword, and `getSECFilings`
- `getCorporateActions`, `getDividendData` and `getEarningsCalendar`
- An Event-Based API over REST and Socket.IO that fires alerts on user-defined price or news conditions, listed as "contact us for access"

Two gaps surprise people who assume a premium feed includes everything. The public OnDemand catalogue has **no dedicated Commitments of Traders endpoint**: Barchart publishes COT charts on its website for currency futures and other contracts, across the legacy, disaggregated and Traders in Financial Futures reports, updated Friday afternoons, and some COT series such as dairy contracts live in cmdtyStats, but there's nothing to call for positioning data. And `getCmdtyCalendar`, the economic and commodity event calendar with actual, prior and revised values, refreshes **three times a day**, which is fine for context and useless for trading around a release.

Rate limits aren't published either. They're set per package, volume is part of what you negotiate, and exceeding the cap returns `429 Too Many Requests`. Plan for caching and lower polling frequency, or ask for the Event-Based API so you're not polling at all.

## Cheaper market data, matched to the job

Prices below are entry points for each provider's cheapest paid tier, not like-for-like replacements for a licensed multi-asset feed.

| Provider | Entry price | What that buys | Fits |
| --- | --- | --- | --- |
| Massive (formerly Polygon.io) | $0 Basic; $29/month Starter; $199/month Advanced | Basic: 5 calls/min, end-of-day. Starter: unlimited calls, 15-minute delayed. Real-time starts at Advanced | US equities, bot development |
| Alpha Vantage | Free 25 requests/day; $49.99 to $249.99/month | 75 requests/min at the low paid tier, 1,200/min at the top, plus server-side technical indicators | Low-frequency strategies, indicator-heavy work |
| Alpaca Market Data | $0; $99/month Algo Trader Plus | Free: IEX feed, 30 WebSocket symbols, SIP delayed 15 minutes. Plus: all US exchanges, unlimited streaming symbols, real-time OPRA options | Anyone already trading through Alpaca |
| Intrinio | $150/month Individual; $333/month business startup | Real-time on paid plans, with fundamentals as the strong suit | Fundamentals-heavy and institutional work |
| FXMacroData | Free USD tier; $50/month Individual; $250/month Business | Free: 100 requests/day, 15-minute delayed USD releases. Paid: 1M requests/month, 300/min bursts, COT for major currency futures | FX macro, event studies, release calendars |

For a US stock or options project, the comparison that matters is $500/month before exchange fees against $125 or $250 a month with no exchange schedule attached. 👉 [Compare the MarketData.app tiers](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## When Barchart is the wrong purchase

Three profiles where the $500 floor never makes sense:

**You only need US equities or options.** Barchart's premium buys multi-asset coverage you won't touch. A single-market provider does the same job for a fifth of the entry price.

**Your strategy runs on daily or hourly bars.** Delayed data and end-of-day history are enough for a rebalancing model. Paying for real-time latency you don't use is the most common overspend in this category.

**You're an individual developer with no redistribution plans.** Exchange fees exist because data gets redistributed and displayed. If you're the only consumer, you're paying for entitlements you'll never exercise.

Barchart earns its price when the data itself is the product: a futures or grain desk, a platform embedding a licensed feed into a customer-facing app, a publisher needing commodity statistics and USDA pricing in one contract, or a firm that wants exchange entitlements handled by someone else. It's also worth saying plainly that OnDemand is a market data product, not a general web dataset, so it's the wrong tool for news monitoring or broad web intelligence work.

## Picking one, and what to confirm before you pay

The decision collapses to a few rules. Futures, grains, USDA and multi-asset coverage with a commercial redistribution licence: Barchart, and budget for the exchange schedule from day one. US stocks, ETFs and options through an API with real-time OPRA chains: MarketData.app at **$125/month** on Quant, with the 30-day trial letting you test your actual call volume first. A US equity bot on a tight budget: Massive Starter at $29/month, accepting 15-minute delays. FX macro and positioning data: FXMacroData at $50/month.

Before signing anything with Barchart, get four things in writing: which exchanges and latency tier your quote includes, whether storage and redistribution rights are covered, how far back tick-level history goes for the instruments you backtest, and what happens when you hit the rate limit. Those four answers move the real monthly cost far more than the package tier does.

👉 [Start the 30-day trial on MarketData.app](https://www.marketdata.app/marketdata/aff/go/frvpsa)
