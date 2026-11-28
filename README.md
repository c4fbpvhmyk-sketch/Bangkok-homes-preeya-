# Bangkok Homes

Property listings website for Bangkok, with cheap makeover packages and a cleaning upsell.

## What is here now

`public/index.html` is the working mockup: a single page that runs in any browser with no server.
Data is saved only in the visitor's own browser for now, and the team area uses a test PIN (1234).
It is a blueprint for the real site, not the finished product.

`public/data/` holds BaanScope open data (CC BY 4.0, https://baanscope.com), used on the Market page with attribution.

## Free plan

1. **Hosting:** Cloudflare Pages (free, commercial use allowed). Connect this repo and set the build output folder to `public`. No build command is needed for the mockup.
2. **Phase 1, real build:** listings, building pages, enquiries, a team area with real sign-in, makeovers and cleaning bookings. Data is stored in Supabase (free tier; it pauses after about a week with no visitors).
3. **Phase 2:** market data, rental yield, and the AI helper that turns a pasted post into a listing.
