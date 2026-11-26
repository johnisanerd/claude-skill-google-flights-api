# claude-skill-google-flights-api

A [Claude and agent skill](https://agentskills.io/specification) that turns Google Flights into a structured flight search API, powered by the [Google Flights Actor](https://apify.com/johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Give it departure and arrival airport codes plus dates and it returns structured flight results: price, airlines, times, stops, duration, and booking tokens, plus route-level price insights. One-way, round-trip, and multi-city, with filters for price, stops, and airlines across 29 languages and 39 countries.

## Install

```bash
npx skills add johnisanerd/claude-skill-google-flights-api
```

The skill lives in the `apify-google-flights-api/` folder. You can also copy that folder straight into your agent's skills directory.

```bash
git clone https://github.com/johnisanerd/claude-skill-google-flights-api.git
mkdir -p ~/.claude/skills
cp -R claude-skill-google-flights-api/apify-google-flights-api ~/.claude/skills/apify-google-flights-api
```

## Powered by

- Actor: [Google Flights API](https://apify.com/johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search?fpr=9n7kx3&fp_sid=skillrepo) (pay per page, MCP-ready)
- Companion skill: [claude-skill-flight-price-api](https://github.com/johnisanerd/claude-skill-flight-price-api)
