# Webshare Rotating Residential Proxies: What $1.40/GB Buys, How City/ZIP/ASN Targeting Works, and Why Your Dashboard Selection Doesn't Stick

Webshare sells its rotating residential proxies by bandwidth. The 1 GB plan runs $3.50/GB, the rate falls to $1.40/GB at the top of the ladder, and the largest tier totals $4,200. Behind that single login sits an advertised pool of 80M+ residential IPs across 195 countries. Since Webshare's October 2026 help-doc update, Rotating Residential is also the only Webshare plan that can target a US state, a city, a US ZIP code or an ASN. That last part is where most buyers get stuck: the targeting is written into the proxy username, and choosing a location in the dashboard on its own does nothing.

This page covers what the per-GB ladder costs, how Rotating Residential differs from the much cheaper rotating plans on the same site, which Endpoint Generator settings actually take effect, and what to do when your tool refuses the `p.webshare.io` host.

> **Quick pick.** Testing one target or one city: the 1 GB plan at $3.50 is the cheapest way in. Running a crawl every day: the per-GB rate drops with volume, with price trackers recording $2.75/GB at 10 GB and $2.45/GB at 50 GB in late 2026, so buy the smallest tier above your monthly burn instead of topping up twice.
> 👉 [See the current Rotating Residential per-GB pricing](https://webshare.io/residential-proxy?referral_code=ojw9i0sq22m8)

## What you actually pay per GB

Webshare states the price twice in two different units, which causes a lot of confusion. The product page headline says "Affordable pricing as low as $1.40/GB"; the Product details block at the bottom says "$3.50–4,200.00". Both are correct. $3.50 is the per-GB rate on the smallest plan, 1 GB. $4,200.00 is the total on the largest one, where 3,000 GB at $1.40/GB comes to exactly $4,200. Nobody is quoting a $4,200 monthly fee for a standard plan.

| Plan (bandwidth) | Rate per GB | Monthly total | Who it fits | Order |
| --- | --- | --- | --- | --- |
| 1 GB | $3.50 | $3.50 | Testing whether city or ZIP targeting returns IPs for your target | [1 GB plan](https://webshare.io/residential-proxy?referral_code=ojw9i0sq22m8) |
| 10 GB | $2.75 | $27.50 | Small scrapers, a few thousand page loads a month | [10 GB plan](https://webshare.io/residential-proxy?referral_code=ojw9i0sq22m8) |
| 50 GB | $2.45 | $122.50 | Daily crawls with retries | [50 GB plan](https://webshare.io/residential-proxy?referral_code=ojw9i0sq22m8) |
| 1,000 GB | $1.50 | $1,500 | Production pipelines running continuously | [1,000 GB plan](https://webshare.io/residential-proxy?referral_code=ojw9i0sq22m8) |
| 3,000 GB | $1.40 | $4,200 | The advertised floor rate | [3,000 GB plan](https://webshare.io/residential-proxy?referral_code=ojw9i0sq22m8) |

One caveat on the middle rows. Webshare's own product page publishes only the two ends of the range, $1.40/GB as the floor and $3.50–4,200.00 in the product details. The in-between rates come from third-party price trackers that read the Webshare pricing page in October and November 2026. Ladders shift, so confirm your total at checkout before paying.

The plan is a monthly per-GB subscription, and bandwidth is the only meter: there is no thread count or proxy count to compare as with per-proxy plans. The rest of the spec sheet on the residential page reads 80M+ residential IPs, 153,563 subnets, 195 countries, HTTP/SOCKS5 endpoints and 99.97% uptime. Webshare says the pool is sourced from partners that meet its compliance standards, with most of the network made up of what it calls Tier A model proxies.

👉 [Check what your monthly volume costs before you pick a tier](https://webshare.io/residential-proxy?referral_code=ojw9i0sq22m8)

## The two "rotating" products on Webshare, and which one you're buying

Webshare's rotating proxy page lists two products that share the word "rotating" and very little else.

**Rotating Proxy Endpoint** is a connection method. It cycles through the proxies already sitting in your account instead of assigning new ones, and it works with Datacenter, ISP and Rotating Residential plans.

**Rotating Residential Proxies** is the bandwidth-billed residential pool described above.

The "Buy Rotating Proxy" box on that page prices the first product per proxy, not per GB, and those numbers are not residential pricing:

| Plan | Refresh | Accessible IPs | Price | Order |
| --- | --- | --- | --- | --- |
| 50 proxies | Every 15 min | Up to 200,000/month | $61.77/mo | [50-proxy rotating plan](https://webshare.io/rotating-proxy?referral_code=ojw9i0sq22m8) |
| 20 proxies | Every 15 min | Up to 200,000/month | $24.71/mo | [20-proxy rotating plan](https://webshare.io/rotating-proxy?referral_code=ojw9i0sq22m8) |
| 10 proxies | Every 15 min | Up to 200,000/month | $12.35/mo | [10-proxy rotating plan](https://webshare.io/rotating-proxy?referral_code=ojw9i0sq22m8) |

That product supports bandwidth from 250 GB to unlimited, threads from 500 to 3,000, IP authorization, and it is subject to Webshare's Fair Usage Policy. If you priced Webshare from that box and came away thinking the 80M residential pool costs $12.35 a month, that is the mix-up worth catching before you buy.

Which one fits: the per-proxy plans give you a fixed number of entry points that swap IPs on a schedule, and they are cheaper for light, steady work against targets that don't scrutinize IP reputation. The residential plan charges for traffic and gives you a residential IP in a specific place, which is the only way to reach city, ZIP or ISP-level targeting here. Webshare also sells shared datacenter proxies and static residential (ISP) proxies per proxy, listed at $2.99/month for 100 and $6.00/month for 20 respectively, if you need volume of IPs rather than residential addresses.

## Endpoint Generator: the settings that take effect

The Endpoint Generator is Webshare's single page for building residential connections. Configuration sits on the left, output on the right, and a Quick Test Command sits at the top that you can paste into Terminal or Command Prompt.

### Three ways to authenticate

- **Default user**: your standard username and password. Output appears immediately.
- **Sub-user**: pick from a list and their credentials are pre-filled.
- **Authorized IP**: uses an IP you've authorized instead of username/password.

Switching from Default user to Sub-user or Authorized IP leaves your previous output visible until you actually select a sub-user or an IP, so don't copy the stale block by accident. Switching back to Default user regenerates output right away.

### One location filter at a time, not four

The panel shows country, state, city, ZIP and ASN all at once, which makes it look like you can stack them. You can't. Only these four combinations exist:

- Country only
- Country + State (United States only)
- Country + City
- Country + ZIP code (United States only)

Choosing a second filter replaces the first, so country + state + city is not available. A few consequences worth knowing before you plan a campaign:

- **State doesn't narrow the city list.** Pick Arizona and the city dropdown still shows every city in the country. Since the two can't combine anyway, pick the level you need.
- **ASN can't be combined with a country.** ASN targeting runs across the whole pool, so while a country is selected the ASN field is visible but disabled. Clear the country with the × on its chip first.
- **ZIP and ASN coverage moves.** Both depend on which IPs are in the pool at that moment. If a value returns nothing, try another or drop the filter.

### The username is the filter

This is the line in Webshare's documentation that saves the most support tickets: selecting a location in the interface alone does not apply filtering. The username in your setup determines it.

The five formats, as documented:


username-us-rotate
username-us-state_arizona-rotate
username-us-city_houston-rotate
username-us-postalcode_77001-rotate
username-asn_3-rotate


Note the ZIP field maps to `postalcode_` in the username, not `zip_`. Writing `zip_77001` is one of the most common reasons targeting silently falls back to the whole pool.

In a real request the pieces go together like this: host `p.webshare.io`, port `80`, and a username such as `your_username-us-city_los_angeles` when you want Los Angeles traffic. If your account holds IPs from several countries and you only want one of them, add the country code to the username, `us` or `gb` for example, and you can read those codes off the Proxy List after filtering by country.

👉 [Open the Rotating Residential plan and generate a city-targeted username](https://webshare.io/residential-proxy?referral_code=ojw9i0sq22m8)

### Rotating or sticky

**Rotating** gives each request a different IP endpoint. It behaves the same way as Webshare's older Rotating Proxy Endpoint connection method.

**Sticky** holds one proxy IP for a set duration, controlled by a timer in your dashboard, anywhere from 1 minute to 24 hours. Use it for anything with state: logins, carts, multi-step forms, paginated sessions that break when the IP changes.

With Sticky selected, the Endpoint Output panel adds a Number of Endpoints field you can set as high as 10,000. Output comes in three formats (Endpoint:Port, HTTP, SOCKS5), and you can copy the list or export it as CSV, JSON or TXT.

## When a tool refuses p.webshare.io

Residential connections run through a domain rather than a fixed IP, which is why the host is `p.webshare.io`. Some older programs only accept an IPv4 address, and some networks block that host outright. Two fixes:

1. Open the Proxy List in the dashboard and click the convert symbol next to the domain to get an IP address.
2. If your network rejects the host, use an alternative from Webshare's Gateway IP Address guide. The same gateway IPs work across all your connection methods, so you don't need to rebuild the setup per protocol.

## FAQ

**Why is my city or ZIP targeting returning random IPs?**
The username wasn't changed. Selecting a city in the dashboard doesn't filter anything; the credentials are what route the request.

**Do I write `zip_` or `postalcode_`?**
`postalcode_`. The interface label says ZIP code, the username key is `postalcode_`, as in `username-us-postalcode_77001-rotate`.

**Can I target a state and a city together?**
No. Country pairs with exactly one of state, city or ZIP. State and ZIP are US-only; city works under any single country.

**How do I target a specific ISP?**
Use ASN, for example `username-asn_3-rotate`, after clearing the country filter. ASN selection runs across the entire pool.

**Can I buy bandwidth for one country only?**
Billing is per GB regardless of geography. You restrict traffic by putting the country code in the username, not by buying a country-specific plan.

**Rotating or sticky for a checkout flow?**
Sticky, with a timer long enough to cover the whole flow. Rotating will change the IP mid-session and break it.

## How to choose

- Pulling public pages, one request at a time, no session state: Rotating sessions with a country filter, on the smallest bandwidth tier that covers your monthly traffic.
- Logged-in flows, carts, multi-step forms: Sticky, 1 to 24 hours, and generate the endpoint list you need (up to 10,000) as CSV or JSON.
- A campaign that lives or dies on a specific city, ZIP or ISP network: Rotating Residential, because as of Webshare's October 2026 documentation it is the only plan here with state, city, ZIP and ASN targeting.
- A few hundred requests a day against targets that don't check IP reputation: the per-proxy rotating plans at $12.35 to $61.77 can undercut buying gigabytes.

Two things to settle before you pay. First, match the tier to your real monthly burn, since bandwidth is metered and a plan that's too small means buying a second one mid-month. Second, remember that auto-renewal is a dashboard toggle and cancelling isn't the same as a refund request, which goes through support separately. The free tier of 10 proxies with no card required is a datacenter product, so it won't tell you whether city or ASN targeting works for your target; the 1 GB plan is the cheapest way to find out.

👉 [Start on the 1 GB tier and test your own targets](https://webshare.io/residential-proxy?referral_code=ojw9i0sq22m8)
