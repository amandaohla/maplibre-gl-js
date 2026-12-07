# Vercel routing app

This repository is a large MapLibre GL JS source checkout. The deployable, lightweight routing app lives in `vercel-site/`; Vercel is configured to publish only that static output directory, without installing this library's development dependencies or running its tests/build.

## Deploy

1. Import `amandaohla/maplibre-gl-js` into Vercel and select the `feature/freeroute-routing-example` branch.
2. Keep the project root set to the repository root. `vercel.json` sets a no-dependency static build and publishes `vercel-site/`.
3. Deploy. The site uses MapLibre GL JS and FreeRoute directly from the browser; it has no server function, Supabase dependency, secret, or app build step.

## App

Open the deployed page, enter addresses or `longitude, latitude` coordinates, choose driving, walking, or cycling, and select **Get route**. Addresses use FreeRoute's search geocoder; directions use `POST /v1/directions/{profile}`. The map shows the returned GeoJSON route and origin/destination markers. Distance is shown in miles and kilometres, with the service's estimated duration.

The app assumes FreeRoute permits browser requests from your deployment origin (CORS) and returns GeoJSON directions with `summary.distance` in metres and `summary.duration` in seconds, as in the OpenRouteService-compatible response format. If the hosted API rejects browser origins or has a different response schema, the API owner must enable CORS or the app needs a server-side proxy.

MapLibre GL JS and Questrial are loaded from public CDNs; OpenFreeMap supplies the map style. An internet connection is required. This is a static deployment; Vercel does not package the repository's tests or full library source into the published site.
