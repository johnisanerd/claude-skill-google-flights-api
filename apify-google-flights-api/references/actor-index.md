# Actor index: Google Flights API

The primary Actor for this skill, plus travel Actors worth chaining. The agent reads this after `SKILL.md` to pick the right Actor for a specific user intent.

| Platform | User intent | Actor ID | Tier | Notes |
|----------|-------------|----------|------|-------|
| Google Flights | Flight search results for a route as JSON | `johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search` | community | Pay per page. One-way, round-trip, multi-city (`multi_city_json`). Filters: `max_price`, `max_stops`, `airlines`, `exclude_basic`. 29 languages, 39 countries. |

## Chain with other travel Actors

| User intent | Actor ID | Notes |
|-------------|----------|-------|
| Hotel search results for the destination | `johnvc/google-hotels-search-scraper` | Pair flights with stays. |
| Destination ideas by budget from a home airport | `johnvc/google-travel-explore-api` | Explore-style destination feed. |
| Ground directions at the destination | `johnvc/google-maps-directions-api` | Airport to hotel legs. |

## How to extend

1. Search candidates: `apify actors search "google flights" --json --limit 20 2>/dev/null`
2. Fetch the input schema: `apify actors info "johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search" --input --json 2>/dev/null`
3. Add a row above with the user intent that should trigger it.

Note: `Tier` here is `community` because these are third-party Actors published by John Cole on the Apify Store, not Apify-maintained Actors.
