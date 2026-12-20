# marketdata.app Pricing: $0 to $333 a Month, What Each Tier Includes, and Which Plan Most Traders Actually Need (Full Table + Real First-Year Cost)

Market Data (marketdata.app) sells US stocks, options, ETFs, mutual funds and closed-end fund data through a REST API, a Python SDK and a Google Sheets add-on, all on one membership with no add-ons. Current prices: Free Forever at $0, **Starter at $12/month on an annual commitment** ($30 month-to-month), **Trader at $30/month annually** ($75 monthly), Quant at $125/month, Prime at $250/month, and Commercial starting at **$333/month** billed quarterly.

Most people who want option chains in Sheets or a small API script stop at Starter. You need Trader when live options quotes matter, and Commercial when anyone other than you will see the data. The rest of this page covers what each plan's credits actually buy, what the 30-day trial will not show you, and where "real-time" applies and where it does not.

> **Quick pick:** Starter, $12/month billed annually ($144/year) or $30 month-to-month. It adds 5 years of history, real-time stock quotes inside Sheets and premium endpoints; options stay 15 minutes delayed. 👉 [Start the 30-day free trial on Starter](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## All six plans side by side

| Plan | Price | Credits & Sheets formulas | Data delay & history | Sign up |
| --- | --- | --- | --- | --- |
| **Free Forever** | $0 | 100 API credits/day, 100 formulas, standard endpoints | Stocks and options 24h delayed, 1 year history | [Open a free account](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| **Starter** | **$12/mo annual** ($144/yr) or $30/mo | 10,000 credits/day, 10,000 formulas, premium endpoints | Stocks real-time in Sheets, options 15m delayed, 5 years history | [Get Starter pricing](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| **Trader** | **$30/mo annual** ($360/yr) or $75/mo | 100,000 credits/day, 100,000 formulas | Stocks and options real-time, unlimited history | [Compare Trader at checkout](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| **Quant** | $125/mo, monthly only | 10,000 credits/minute, unlimited formulas | Real-time data, unlimited history | [See the Quant plan](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| **Prime** | $250/mo, monthly only | 100,000 credits/minute, unlimited formulas | Real-time data, unlimited history | [See the Prime plan](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| **Commercial** | From **$333/mo**, billed quarterly | WebSocket streaming plus REST, tick-level data | Real-time stocks and options, commercial display license | [Request the 14-day Commercial trial](https://www.marketdata.app/marketdata/aff/go/frvpsa) |

Every self-serve plan (Free through Prime) carries an Internal Use license and a single-IP API key. Real-time quotes on Starter and above require non-professional status, which is a regulatory category, not a marketing qualifier. Support runs Docs only on Free, Monday–Friday on Starter and Trader, seven days on Quant and Prime. Payment is by major credit card or PayPal.

The delay table matters more than the credits table for most buyers, because the same word "real-time" means different things depending on where you read it:

| Feed | Free | Starter | Trader / Quant / Prime |
| --- | --- | --- | --- |
| Options quotes and full OPRA chains | 24h delayed | 15m delayed | Real-time |
| Stock quotes in Google Sheets | 24h delayed | Real-time | Real-time |
| Stock quotes via API | 24h delayed | 15m delayed | 15m delayed |
| SmartMid real-time midpoint (Sheets and API) | Yes | Yes | Yes |
| Historical data | 1 year | 5 years | Unlimited |

## What the annual discount is actually worth

The pricing page advertises "Annual Billing 60% off the monthly price when paid annually," and the two discounted tiers match that arithmetic exactly. Starter falls from $30 to $12, Trader from $75 to $30. That is a real $216 saved in year one on Starter ($360 vs $144) and $540 on Trader ($900 vs $360). Those figures repeat every year you stay on annual billing, so a two-year Starter commitment costs $288 instead of $720.

The discount comes with a commitment, which is the part the homepage price block compresses into a footnote. You cannot pay $12 for one month and walk away; the $12 rate assumes a year. The official FAQ suggests starting monthly to test real-time data and then upgrading whenever you're ready, and it says unused time on an annual plan is credited toward the upgrade. So the low-risk path is one month at $30, then switch to annual once the feed behaves the way you need it to.

Quant and Prime have no annual option at all. The pricing table lists annual billing as N/A on both, so the real cost is $1,500 and $3,000 a year with no discount available.

Commercial is where budgets break. The official ladder is $333/month for months 1–6 ($999 per quarter), $666/month for months 7–12 ($1,998 per quarter), then $999/month from month 13 onward ($2,997 per quarter). Adding the published steps gives **$5,994 for the first year and $11,988 for the second**, after which the rate holds. When you compare that against a $144 Starter subscription, be clear about what you're buying: a display license that lets you show the data to your own users, with no exchange fees and no per-user fees as your audience grows.

## What the 30-day trial can and cannot test

The trial is 30 days, needs no credit card, and when it ends the account drops to Free Forever rather than being charged. It does not include real-time or current-day data. The official reason is exchange regulation: free trials can't carry real-time access for individual non-professional users.

Third-party testing from late 2026, published by optionsstack.com with test dates of November 25 (during market hours) and December 10 (after the close), found that trial option quotes returned the **previous session's end-of-day data**, neither live nor 15 minutes delayed, with one year of history. After the close, stock quotes did show that day's closing prices. Dated option chain requests returned implied volatility and full Greeks during the trial. That is a more specific picture than the official wording gives you, and it means the trial is a good test of chain structure, Greeks and historical depth, and a poor test of freshness.

If freshness is the whole point of your project, buy one month of Starter or Trader and use the two-week refund window. The official policy is a full refund within two weeks, and the FAQ is candid that refunds mostly come up when someone is unhappy with real-time or current-day data. Monthly billing exists precisely for this.

👉 [Test real-time options with a monthly Trader subscription](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## How credits get burned, and which tier that puts you on

The official rule is one credit per API request, and if a single request asks for several tickers, each ticker costs a credit. Cached market snapshots are the exception: one request returns the entire US stock market or a complete option chain for 1 credit, and that feature is on paid plans only.

The billing detail that decides plan size is not on the official pricing page. Third-party testing in December 2026 found current option chains billed at one credit per contract returned, while historical (dated) chains bill one credit per 1,000 contracts. A dated 30,366-contract SPX chain cost 31 credits in that test. The same reviewer noted that trimming the bid, ask, mid and last columns from a request brought a 10-contract current chain down to 1 credit instead of 10.

Put those numbers against the plan quotas. A current chain of 3,000 contracts costs 3,000 credits, so Starter's 10,000 daily credits cover about three pulls of a chain that size before you hit the ceiling. Trader's 100,000 credits buy roughly thirty. If your workflow is dated chains and cached snapshots, Starter's quota stretches a long way; if you refresh several large current chains repeatedly, you are on Trader or above, or you are optimizing column selection and request shape.

Quant and Prime change the unit from per day to per minute. Quant gives 10,000 credits per minute, Prime 100,000 per minute, which is what bulk backfills and multi-symbol scans need. There is no unlimited plan in the lineup; the FAQ says the company doesn't sell one because it can't provision for unknown volume, and that anything above 100,000 requests per minute gets a custom quote.

## Where "real-time" applies, and where it doesn't

Three different feeds sit behind the word, and two of them surprise people after they pay.

Options are the straightforward part: 24 hours delayed on Free, 15 minutes delayed on Starter, live on Trader and above.

Stocks are split by delivery channel. In Google Sheets, paid plans give real-time quotes. Through the API, every self-serve plan including Trader, Quant and Prime is **15 minutes delayed**. If you are building a dashboard on the REST API and expecting live last-sale prices, that expectation is wrong at $30, $125 and $250 a month alike.

What is available everywhere, including Free, is SmartMid, a real-time midpoint stock price in both Sheets and the API that requires no exchange entitlement. For mid-price marks and spread work it may be enough; for anything that needs the tape, it is not a substitute.

The other constraint is eligibility. Real-time data on self-serve plans is limited to users who qualify as non-professionals. If you're registered with a firm, or your use falls under professional categories, the self-serve real-time columns aren't available to you and Commercial is the licensed route.

## Limits that don't appear on the pricing page

Self-serve API keys work from one IP address at a time. In the third-party test, changing IPs between requests triggered a five-minute block on the account. That is fine for a laptop or a single VPS and painful for anything distributed; the Commercial plan is the one that explicitly allows multiple IP addresses.

Asset coverage stops at US equities, options, ETFs, mutual funds and closed-end funds. Futures, currencies, crypto, bonds and economic indicators are all listed as coming soon, so anyone who needs cross-asset data is waiting.

Historical depth is capped at one year on Free, five on Starter, and unlimited from Trader up, and the same tiers apply to mutual fund end-of-day prices. The license is Internal Use on every plan below Commercial, which means you can analyze and build for yourself but not display the data to your own users.

## Who shouldn't buy this

If your only need is daily closing prices for a watchlist, the Free tier's 100 credits a day and 24-hour delay likely cover it, and paying $144 a year adds little. If you need redistribution or a public-facing dashboard and your budget is under $333 a month, this is the wrong vendor at this stage, and the honest alternatives sit in a similar bracket: commercial-display options data tends to start around $333–$625 a month, personal options APIs with real-time data run roughly $40–$200 a month, and institutional OPRA history starts near $1,000 a month. Those are ballparks from published pricing pages, not endorsements.

If you trade futures, FX or crypto, the coverage isn't there yet. And if you are a professional user, the real-time tiers on self-serve plans don't apply to you regardless of which plan you pick.

## Picking a plan

- Chains and quotes in Sheets, end-of-day or 15-minute tolerance: **Starter at $12/month annual**. You get five years of history and real-time stock quotes in Sheets for $144 a year.
- Live options quotes for active trading, still in Sheets or light API use: **Trader at $30/month annual**. It is the cheapest tier where the options feed is live, and the $360 annual price is less than five months of Starter's monthly rate.
- Bulk backfills, multi-symbol scans, or a per-minute quota instead of a daily one: **Quant at $125/month**, or Prime at $250 if 10,000 credits per minute is the bottleneck.
- Anything shown to other people: **Commercial from $333/month**, with a 14-day trial through sales rather than self-serve checkout.

Two things to confirm before you enter a card. First, whether you qualify as a non-professional, because that determines whether the real-time columns exist for you at all. Second, whether your use is internal only, because the display license is the single biggest price step in the whole lineup and it doesn't come bundled with any self-serve plan.

👉 [Check current plan pricing and start the free trial](https://www.marketdata.app/marketdata/aff/go/frvpsa)
