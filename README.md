# SG–MY Cross-Border Dashboard

Live at **https://sgmydash.backkampung.com**

A single static page for Singapore–Malaysia travellers: Malaysia fuel
prices, expressway jam reports, Causeway checkpoint conditions with a
best-time-to-cross hint,
SGD→MYR rates (CIMB vs Wise with a fee calculator), weather for
Singapore / Johor Bahru / Muar, Singapore PSI by region, and SG + Malaysia
(+ Johor) holidays with the next long weekend highlighted. In English, 中文
and Bahasa Malaysia. A floating share button shares the page via the
device share sheet (or copies the link).

## How it stays fresh

- **FX rates** — fetched live on every page open from Wise and CIMB. If
  the rate cannot be read, the rates show N/A — there is no fallback rate.
- **Checkpoints, expressway jams, weather, PSI** — fetched live on every
  page open and
  every 10 minutes while open. **Holidays and fuel prices** — fetched on
  page open; holidays re-checked at midnight.
- **Best time to cross** — each checkpoint direction shows the historically
  smoothest window for today (or tomorrow, once today's has passed), based
  on approach-speed samples collected every 30 minutes over the past few
  weeks. It is a pattern, not a prediction or a guarantee.
  A loading screen covers the page until the first pull finishes, so the
  first thing you see is live data, not the baked snapshot. The baked
  snapshot (15 Nov 2026 values) is an embedded fallback — it is what the
  page shows with JavaScript disabled. If live data cannot be read, the
  affected card shows N/A, and a failed background refresh never wipes
  data that is already showing.
- **Refresh button** — on the Send card, dim and disabled while the rate is
  fresh, lit and clickable once it is over 5 minutes old. FX never
  auto-refreshes.

## Sources (quoted on every card)

| Card | Source |
| --- | --- |
| Checkpoints | LTA DataMall Traffic Speed Bands v4 + Traffic Incidents. Approach-road speed bands (BKE / AYE, both directions) only — **not** immigration clearance time, and no public source publishes clearance times. Singapore side only. |
| Send SGD→MYR | CIMB Singapore board rate, scraped from the `rateList` field at cimbclicks.com.sg/sgd-to-myr (zero fees); Wise live mid-market rate from wise.com/rates/live, used unrounded. |
| Weather | Singapore: NEA (data.gov.sg, no key) — island-wide summary of the 2-hour forecast across 47 areas, with the areas currently expecting rain listed. Johor Bahru: OpenWeather, averaged across 5 points in the JB district. Muar: OpenWeather, single point. |
| PSI | data.gov.sg `v1/environment/psi`, no key. |
| Holidays | Singapore (MOM), Malaysia federal and Johor state holidays are all curated files. School holidays (SG: MOE; MY Group B: KPM) are range entries mixed into the same per-year files, shown interleaved with public holidays in one date-sorted list in the Holidays card (told apart by their date range and break name). |
| Fuel prices | data.gov.my weekly fuel price catalogue (RON95 / RON97 / Diesel, with BUDI95 / BUDI subsidised prices where they apply). Announced Wednesdays, effective Thursdays. |

## A note on the Wise calculator

The rate shown is an estimate — the rate you get in the Wise app may differ
slightly. Check in the Wise app before sending.

## Repo layout

```
index.html                        the page (single static file)
CNAME                             sgmydash.backkampung.com
fonts.css                         self-hosted fonts (no external requests)
og.jpg                            social share preview image (1200×630)
terms.html                        terms of use
data/sg-holidays-2026.json        Singapore holidays, curated (MOM)
data/sg-holidays-2027.json        Singapore holidays, curated (MOM)
data/my-holidays-2026.json        Malaysia federal holidays, curated
data/my-holidays-2027.json        (Prime Minister's Department schedule)
data/johor-holidays.json          Johor state holidays, curated
```

## Notes

- No secrets or keys anywhere in this repo.
- CIMB's rate is read from its public page: if CIMB changes the layout,
  the CIMB rate shows N/A.
- Some Malaysia/Johor holiday dates depend on moon sighting and are
  subject to official announcement.
