# Link My Books QuickBooks integration: which QuickBooks plan do you need, what actually lands in your ledger, and what does it cost? (Plus the Walmart Canada and TikTok exceptions)

Link My Books works with QuickBooks Online and nothing else. QuickBooks Desktop and QuickBooks Self-Employed are both ruled out in the company's own help documentation, and sole traders are limited to Simple Start even if they'd rather be on Plus. Past that gate the questions turn to money: plans are metered on a 30-day rolling average of your order count plus the number of sales channel accounts you connect, and the entry figure is $17 per month on the QuickBooks app store listing against $20 per month on the published per-plan ladder.

Below are the compatibility rules that quietly disqualify people, what a settlement looks like once it lands in your books, the setup mistake that can lock you out of configuration entirely, and what the metering does to your bill as volume climbs.

> **Quick version.** Start the 14-day free trial (no credit card, no passwords), connect QuickBooks Online, then pick a tier by channel count: 1 channel → Lite, 2 → Plus, up to 5 → Pro, up to 10 → Premium. Order volume moves the price inside each tier, so the entry number is a floor rather than a quote. 👉 [See the current plan ladder and metered pricing](https://linkmybooks.com/pricing?fpr=li-1b8bfa)

## Can you use Link My Books with QuickBooks Desktop?

No. The support documentation is explicit that QuickBooks Desktop and QuickBooks Self-Employed will not work. If either is what you run today, none of the pricing or setup detail here applies to you until you move to QuickBooks Online; the tool posts through Intuit's cloud API and has no desktop bridge.

Your business structure then decides which QuickBooks Online subscription you're allowed to pair it with:

- **Sole trader / sole proprietorship:** Simple Start is the only plan that works.
- **Limited company / LLC:** Simple Start, Essentials, Plus or Advanced.

The sole-trader restriction is worth checking before you buy either subscription. A sole trader who upgrades to Essentials for the extra reporting gets a QuickBooks plan that Link My Books can't post to, and the fix is to downgrade QuickBooks, not to change anything in Link My Books. Multi-currency sellers have a second constraint on top: the QuickBooks plan must itself support multi-currency, which usually pushes you above Simple Start.

Link My Books also connects to Xero, where every plan works but the Ignite (UK) / Early (US) tiers cap how many invoices and bills you can create each month. One settlement produces one invoice, a settlement that straddles month end produces two, and the COGS feature can run into the 10-bill ceiling on those tiers.

One more gate that isn't about QuickBooks at all: the setup wizard isn't finished until a bookkeeping platform is connected. Connecting your Amazon or Shopify store on its own leaves the account incomplete.

## What do the plans cost, and what changes between them?

Two variables set your bill: the average number of orders across your sales channels measured on a 30-day rolling basis, and the number of sales channel accounts you connect. Every plan includes unlimited users, supports up to 1,000,000 orders per month, includes historical catch-up and a bookable 1:1 video onboarding call.

| Plan | Sales channel accounts | Entry price (up to 15 orders/month) | Settlement history | Start here |
| --- | --- | --- | --- | --- |
| Lite | 1 | $20/month | 3 months | [Check Lite pricing](https://linkmybooks.com/pricing?fpr=li-1b8bfa) |
| Plus | 2 | $27/month | 12 months | [Check Plus pricing](https://linkmybooks.com/pricing?fpr=li-1b8bfa) |
| Pro | 5 | $39/month | 18 months | [Check Pro pricing](https://linkmybooks.com/pricing?fpr=li-1b8bfa) |
| Premium | 10 | $45/month | 24 months | [Check Premium pricing](https://linkmybooks.com/pricing?fpr=li-1b8bfa) |

"Sales channel accounts" means Amazon, eBay, Shopify and Etsy stores, counted individually. Two Shopify stores need a two-channel plan; a seller running Amazon Europe plus Amazon North America needs two as well. Amazon marketplaces inside one region don't each count, since connecting a region connects every marketplace in it.

Order volume then moves you up the ladder within whichever tier you picked:

| Orders per month | Lite | Plus | Pro | Premium |
| --- | --- | --- | --- | --- |
| Up to 15 | $20 | $27 | $39 | $45 |
| 1,000 | $47 | $55 | $68 | $104 |
| 10,000 | $112 | $124 | $137 | $174 |

Two things to sort out before you budget. The QuickBooks app store listing quotes "from $17 per month" while the published ladder starts at $20, and the two weren't updated on the same date, so confirm the figure you'll actually be invoiced for on the pricing page. Prices are quoted in GBP, USD or AUD, which is why figures copied between markets don't reconcile; a number lifted from a UK page won't match a US invoice. The subscription also runs on a 1-month or 12-month initial term depending on the plan you choose, so annual billing exists, though the published per-plan figures above are the monthly rates.

## What does Link My Books actually post into QuickBooks?

One summary entry per payout, not one per order. Each settlement from Amazon, Shopify, eBay or the rest is broken into sales, refunds, fees and taxes, pushed to QuickBooks as a summary invoice for that payout, and matched against the bank deposit it corresponds to. The help documentation describes each settlement arriving as a sales journal entry with the settlement audit report linked to it, so there's a paper trail from the bank line back to the payout breakdown.

That design is the whole point of the tool and also its main limitation. If you want every order as its own transaction in QuickBooks, this isn't the shape you're after, and no amount of configuration will change it. What you get instead is a ledger whose bank balance agrees with reality at the end of every settlement, which is the part manual bookkeeping usually gets wrong.

Tax handling sits on top of the same entries. Rates are applied by jurisdiction, product grouping lets you split standard, reduced and zero-rated goods, and grouping can follow the Product Tax Codes already set in Seller Central. The Guided Tax Wizard covers UK, US and Australian setups regardless of how many VAT registrations you hold, Australian GST splits domestic from export sales automatically, and US sellers get figures that line up with 1099-K statements.

Link My Books won't tell you how to treat any of it. The company states plainly that it can't give tax or accounting advice and will only help with software configuration, so the filing decisions stay with you or your accountant.

## What happens if you quit the setup halfway?

Your account can end up in a state where the Settlements page loads normally but Account Settings throws a **500 "Oops We've Lost You"** error, and you can't finish configuring anything. The help documentation names the cause: the setup wizard (sales channel connection, bookkeeping software connection, and Accounts & Taxes configuration) has to be completed end to end in a single session. Abandoning it partway is what triggers the lockout.

Two different setup times get quoted, and they measure different things. Connecting a single sales channel takes an average of 2–3 minutes at an "Easy" difficulty rating. The QuickBooks app store's "15 minutes" refers to the whole setup, from connecting channels through to switching on autopilot. Budget the 15 and don't start the wizard ten minutes before you have to leave.

The four steps themselves are short: begin the trial with your QuickBooks login, authorise the sales channel read-only, confirm the accounts and tax rates (defaults are pre-filled from the company's seller data), then set the date from which data should start posting.

## Which sales channels connect, and which don't?

Amazon leads the list and covers every region, with marketplaces spanning the USA, Canada, Mexico, UK, Germany, France, Italy, Spain, Netherlands, Sweden, Poland, Japan, Singapore, Turkey, Brazil, Australia, India, UAE, Saudi Arabia and China. There's no cap on how many marketplaces you connect.

- **Shopify:** click "Install app" during connection. Shopify Payments, PayPal, Klarna, Clearpay and other gateways are all handled.
- **eBay:** connects to whichever eBay account you're signed into, so if it keeps grabbing a personal buying account, sign out of eBay or use a private window first.
- **Etsy:** click "Grant access".
- **Square:** click "Allow" and optionally name the account.
- **WooCommerce:** generate a Consumer Key and Consumer Secret under WooCommerce → Settings → Advanced → REST API with **Read** permission (older stores find it under Settings → API → Key/Apps), then paste them plus your store URL.
- **Walmart:** requires a Client ID and Client Secret from the Walmart Developer Portal with Link My Books set as Solution Provider and Reports permission set to View Only. **Walmart Canada is not supported** and the connection cannot be completed for Canadian seller accounts.
- **TikTok Shop:** currently limited to the UK and US shops.

Adding a second store uses the identical flow; the only difference is the entry point, which is **Add new account** in the top-right dropdown.

One piece of noise worth ignoring: reminder emails telling you to "complete your setup" are tied to each person's own login address. If you were added as an additional user under a different email, they keep arriving even after everything is configured. If settlements are posting, the emails are wrong, not your account.

## Trial, history, and the rest of the bill

The 14-day free trial needs no credit card and no password beyond your QuickBooks login, and it imports the last 90 days of settlements so you can see real reconciliations before paying. Paid plans reach back further, up to 24 months depending on which tier you're on, and extra history beyond that is available for a one-off fee.

Cancellation terms are worth reading before you commit, because they're stricter than the trial suggests. Your subscription runs to the end of the paid period, the account then goes read-only for 90 days, and after that the data is permanently deleted. Payments already taken are not refunded, mid-cycle downgrades on a monthly plan get no pro-rated credit, and annual customers who downgrade mid-term receive an account credit rather than money back.

Then there's the bill nobody counts. QuickBooks Online is a separate subscription, and the sole-trader rule pins you to Simple Start whether or not that plan has the reporting you want. Add multi-currency requirements and the QuickBooks side can cost more than Link My Books does. Total cost of ownership is Link My Books' metered fee plus whichever QuickBooks Online plan your structure and currency needs allow, and only one of those two numbers is on the Link My Books pricing page.

👉 [Compare the plans against your order volume and channel count](https://linkmybooks.com/pricing?fpr=li-1b8bfa)

## Who shouldn't buy it

- **QuickBooks Desktop or Self-Employed users.** No integration exists. Migrating accounting systems to save bookkeeping time is a bigger project than the time saved.
- **Walmart Canada sellers.** The connection can't be completed, and a Canadian reviewer said exactly that in a February 2026 review.
- **TikTok Shop sellers outside the UK and US.** Those are the only two shops integrated today.
- **Anyone who needs a non-English interface.** The app store lists English only.
- **Sellers who want order-level entries in QuickBooks.** The settlement summary is the product.
- **Very small single-channel sellers.** Intuit ships its own Amazon, Shopify, eBay and Etsy connectors inside paid QuickBooks Online plans, and they post at order level; below a few hundred orders a month that may be enough. A settlement connector earns its fee once a bank deposit stops matching anything and someone has to take it apart by hand.

## What do buyers actually say?

The QuickBooks app store shows 151 ratings spread across 147 five-star, 2 four-star, 0 three-star and 2 one-star, with 19 pages of reviews. The recurring praise is for the QuickBooks integration itself, responsive support and accurate syncing across channels. The recurring complaint is first-time setup, particularly connecting Amazon accounts. Recent reviews skew heavily UK and positive, with titles like "Saves time and hassle" and "Indispensable tool for e-commerce"; the visible negative outlier is the Walmart Canada review from 10 February 2026, which matches the documentation.

Link My Books' own site claims a 4.99/5 rating, which is a marketing figure rather than a third-party one; the app store distribution is the number to trust. Its scale claims (8,000+ sellers since 2018, 75%+ with some form of accounting error, Shopify sellers saving six hours a month) are likewise self-reported and unverified.

## FAQ

**Does Link My Books work with QuickBooks Desktop?**
No. QuickBooks Online is required; Desktop and Self-Employed are both unsupported.

**Can a sole trader use the Plus plan?**
Not with Link My Books. Sole traders and sole proprietorships are restricted to Simple Start. Limited companies and LLCs can choose Simple Start, Essentials, Plus or Advanced.

**How much history can I import during the trial?**
The last 90 days of settlements. Paid plans go back further, up to 24 months depending on the plan, with additional history available for a one-off fee.

**Is Walmart Canada really unsupported?**
Yes. Link My Books cannot connect to Walmart Canada seller accounts, and the connection steps can't be completed for them.

**Do I need bookkeeping knowledge?**
No. The guided wizard walks through accounts and tax rates with pre-filled defaults, and every plan includes a free bookable 1:1 onboarding call. The company won't give tax or accounting advice, though, so filing decisions remain yours.

## How to choose

Work backwards from your QuickBooks account, because it eliminates options faster than price does. On QuickBooks Online as a limited company, all four QuickBooks plans are open and the Link My Books decision comes down to channels: one store on one marketplace fits Lite; a second store or a second marketplace pushes you to Plus; five or more accounts, which is common for sellers spread across Amazon regions, eBay and Etsy, needs Pro; ten needs Premium. A sole trader starts by confirming Simple Start covers the reporting they need, since that's the only QuickBooks plan available to them.

Three checks before you pay for anything: confirm your QuickBooks version and, if you sell in multiple currencies, that your plan supports them; confirm every marketplace you sell on appears in the supported list, with Walmart Canada and non-UK/US TikTok Shop the two live exceptions; and run the trial on your real data first, because the order volume it reveals is what sets your actual monthly price rather than the entry figure.

👉 [Check the plan that matches your channels and order volume](https://linkmybooks.com/pricing?fpr=li-1b8bfa)
