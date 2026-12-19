# EatTogether API

Finds the fairest restaurant for two or more people to meet at. Given everyone's location and preferences, it searches around the group, gets real travel times for each person, and ranks restaurants so no one ends up with a much longer trip than the others.

## How it works

1. **Search.** Finds candidate restaurants around the group's centroid (with extra search centers and an expanding radius when there are too few results) using the Google Places API.
2. **Travel times.** Pulls a route matrix (drive, walk, bike or transit) from every person to every candidate.
3. **Score.** Ranks candidates in one of two modes:
   - `simple`: travel fairness plus a cuisine filter and price cap.
   - `extraFair`: each person ranks what they care about (distance, cuisine, price, vibe). Cuisine gets graded partial credit through a cuisine-family taxonomy (for example, ramen counts partly toward "japanese" and "asian"), and the score balances the group's total travel against the worst-off person's trip.
4. **Return** the top 20 for a swipe-style picker in the iOS client.

## API

`POST /api/suggest`

```json
{
  "users": [{ "lat": 37.87, "lng": -122.26 }, { "lat": 37.80, "lng": -122.27 }],
  "travel_mode": "TRANSIT",
  "mode": "extraFair",
  "preferences": [
    { "priorities": ["distance", "cuisine", "price", "vibe"], "cuisineTypes": ["ramen_restaurant"], "maxPrice": "PRICE_LEVEL_MODERATE", "vibe": "niche" },
    { "priorities": ["price", "distance", "cuisine", "vibe"] }
  ]
}
```

`GET /api/health` returns status and version.

## Run it

```bash
npm install
export GOOGLE_MAPS_API_KEY=...   # Google Maps Platform key (Places + Routes)
npm run dev            # or: npm run build && npm start
npm test               # Jest unit + integration tests
```

Deploys to Railway (`railway.toml`).

## Stack

TypeScript, Node.js, Express 5, Jest + Supertest, Google Places and Routes APIs.
