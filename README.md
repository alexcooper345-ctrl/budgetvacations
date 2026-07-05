# BudgetVacations — deploy guide

A single-file travel app (`index.html`) plus three optional serverless functions (`api/`).
Everything runs free.

## What's live out of the box (no keys, no server)

- **Weather** — [Open-Meteo](https://open-meteo.com/en/docs), called directly from the browser. Free, no key.
- **Exchange rates** — [ExchangeRate-API open endpoint](https://www.exchangerate-api.com/) (`open.er-api.com`), directly from the browser. Free, no key.
- **Flights, hotels, itineraries** — a curated demo engine answers instantly, so the app is always testable.

## Going fully live (flights, hotels, tours)

These providers require keys, which must stay server-side. The included Vercel
functions proxy them; the frontend automatically detects and uses them.

| Endpoint | Provider | Env var | Free tier |
|---|---|---|---|
| `/api/serp-flights` | [SerpAPI Google Flights](https://serpapi.com/google-flights-api) | `SERPAPI_KEY` | 100 searches/month |
| `/api/serp-hotels` | SerpAPI Google Hotels | `SERPAPI_KEY` | shared with above |
| `/api/viator` | [Viator Partner API](https://docs.viator.com/partner-api/technical/) | `VIATOR_API_KEY` | free Basic Access affiliate key |

## Deploy to Vercel (recommended — enables all APIs)

```bash
npm i -g vercel
cd deploy
vercel                       # deploys index.html + api/ functions
vercel env add SERPAPI_KEY   # paste your key
vercel env add VIATOR_API_KEY
vercel --prod
```

## Deploy to GitHub Pages (static — live weather + rates only)

Push this folder to a repo and enable Pages on the root. `index.html` is fully
self-contained; the `/api` calls fail gracefully and the demo engine answers,
while weather and exchange rates stay live.

## Notes

- No key ever ships to the browser — keys live only in Vercel env vars.
- Responses are edge-cached (1–6 h) to stretch the free SerpAPI quota.
- Photos are seeded placeholders (picsum.photos); swap in licensed photography for production.
