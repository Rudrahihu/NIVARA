# NIVARA · Kolkata Waterlog Safe Route

A browser-based decision-support prototype that helps commuters in Kolkata choose safer routes during monsoon waterlogging.

NIVARA is an early prototype, not an official alert service. It does not guarantee road safety. Always follow local authority guidance.

## What it does

- **Hotspot map:** nine known waterlogging spots in Kolkata, shown on an interactive map.
- **Depth estimate:** a predicted water depth for each spot, based on simulated rainfall, past flooding, and approximate drainage and elevation values.
- **Commuter reports:** users can report what they see. A spot shows as *Verified* only when two different devices report it within three hours.
- **Route check:** compares the fastest route with a safer alternative for the chosen vehicle (two-wheeler, auto, car, or walking) and flags any spot on the route that is above that vehicle's clearance.
- **Weather:** the past 24 hours (as a model estimate) and the next 24 hours of rainfall for Kolkata, Howrah, Salt Lake, New Town, Behala and Tollygunge, from Open-Meteo, with a link to official IMD alerts.
- **Photo depth check:** tap three points on a photo of a flooded road, using a reference object of known height, to estimate depth. The estimate is uncalibrated.
- **Offline snapshot:** save the current hotspot depths to use when the connection is poor. Routing needs internet.
- **Pitch demo:** a 15-second scripted run through rain, a commuter report and the three-hour fade. It restores your settings afterwards.

## Run it

No build step or install is needed.

1. Download `kolkata-waterlog-safe-route.html` (or `nivara.html`).
2. Open it in a modern browser such as Chrome or Firefox.
3. The map, routing and weather need an internet connection.

To host it on GitHub Pages:

1. Rename the file to `index.html`.
2. Upload it to a public repository.
3. In Settings → Pages, choose "Deploy from a branch", select `main` and `/ (root)`, and save.

## Project structure

```
nivara/
├── index.html    # the whole app: HTML, CSS and JavaScript
└── README.md     # this file
```

The app is a single file with no dependencies to install. Leaflet loads from unpkg with an integrity hash.

## Data sources

| Data | Source | Notes |
|---|---|---|
| Map tiles | Esri World Street Map | Attribution shown on the map |
| Road routing | OSRM public demo server | Driving roads for all modes |
| Rainfall and forecast | Open-Meteo | Model estimates, not rain-gauge readings |
| Official warnings | IMD website | Linked only, not fetched |
| Hotspot history | News reports | Source links are shown in each hotspot popup |

## Known limitations

- **Coordinates are approximate.** They are cross-checked against public maps, accurate to roughly 50–150 m, and need field verification.
- **Elevation and drainage values are placeholders.** The depth model uses them, so depth estimates are illustrative.
- **Reports are stored in the browser only.** Two-device verification works on one device only until a shared database is added.
- **Photo depth is uncalibrated.** It is a rough indicator, not a measurement.
- **Vehicle thresholds are assumptions.** They are not validated safety standards.
- **Routing uses a driving profile for every mode.** Walking routes follow car roads.
- **Open-Meteo's free plan** is for non-commercial use, has no uptime guarantee, and requires attribution.

## Roadmap

1. Field-check each hotspot with local residents and correct locations.
2. Add a shared database so reports reach all users.
3. Load real elevation and drainage data.
4. Run a monsoon pilot with regular commuters in one area.
5. Add a custom domain and move to a paid weather plan if the pilot grows.

## Testing

Open the browser console and run:

```js
runSelfTests()
```

It runs 21 checks covering the depth bands, the decay and fusion maths, the verification rule, route scoring, time zones, and input cleaning. It prints a table of results and a count, for example `21/21 self-tests passed`.

## Licence

Code: to be decided by the author.

Map data © OpenStreetMap contributors (ODbL). Weather data from Open-Meteo (CC BY 4.0). Leaflet (BSD-2-Clause).

## Author

Rudra Pratap Singh, B.Tech CSE, University of Engineering & Management, Kolkata.

Teammate: [Shradha Ojha], github.com/shradha-ojha.
