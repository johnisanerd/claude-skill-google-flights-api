# Gotchas: Google Flights API (johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search)

Cost guardrails, error recovery, and input quirks. The agent reads this on demand when building inputs or when a run fails.

## Cost guardrails

Pricing model: pay per event. At the time of writing: about $0.01 setup per run, about $0.02 per page of flight results processed, about $0.02 per booking option returned when `fetch_booking_options` is true, plus negligible per-result and start fees. Confirm the live price on the Store card or with `apify actors info "johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search" --json --user-agent apify-awesome-skills/apify-google-flights-api 2>/dev/null` (look at `pricingInfo`).

Estimate before running:

- One route, one date, default `max_pages` 1: about $0.03.
- 20 routes in a loop: about $0.60.
- Booking options on a busy one-way route can add dozens of $0.02 options; leave `fetch_booking_options` off unless the user asked for booking links.

Suggested confirmation thresholds:

- Rough estimate over $5: warn the user.
- Rough estimate over $20: get explicit confirmation before running.
- Always present cost as "around $X", not a guarantee.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| Empty dataset | Bad IATA code or date format | Codes are IATA (LAX, JFK); dates are YYYY-MM-DD and must be in the future. |
| Very few flights | Thin route or aggressive filters | Relax `max_stops` / `max_price`; try comma-separated multi-airport codes. |
| No booking_options | Flag off, or round-trip search | `fetch_booking_options` works on one-way searches only. |
| Wrong-market prices | Currency and country not aligned | Set `currency`, `gl`, and `hl` together. |

## Actor-specific notes

- Multi-city trips go through `multi_city_json` (a JSON array of {departure_id, arrival_id, date} legs); the top-level route fields are ignored in that mode.
- `max_stops` 0 means nonstop only.
- `booking_token` per flight pairs with the booking-options flow; `often_delayed` and `overnight` are flags Google shows only on some flights.
- Output shape: one dataset item per page; flights are nested in the item's `all_flights` array (with `best_flights` / `other_flights` groupings alongside). Flatten client-side for CSV.
- `price_insights` (lowest_price, price_level, typical_price_range, and a recent price_history series when present) is route-level context, not a forecast.
- Fares move constantly; for monitoring, schedule bounded runs rather than large one-off crawls (see the flight price API skill).
