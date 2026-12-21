# Historical Weather Dashboard

Web app that pulls recent hourly weather data for Helsinki from the Open-Meteo API and shows it as a scrollable table, a line chart, and basic stats.

Live version: Currently unavailable :(


## What it shows

Three pages, all pulling data from 32 days ago up to yesterday:

- Temperature (`index.html`): `temperature_2m` in °C
- Wind speed (`view2.html`): `wind_speed_10m`
- Precipitation probability (`view3.html`): `precipitation_probability` in %

Each page lets you switch between the last 20 readings, 24 hours (default), 48 hours, 1 week, and 1 month. Picking a range updates the table, the Chart.js line graph, and eight stats: min, max, mean, median, mode, range, standard deviation, and variance.

## Stack

- HTML, CSS, vanilla JavaScript
- Bootstrap 5.3.8
- Chart.js
- [Open-Meteo Historical Forecast API](https://open-meteo.com/)

## Running it locally

No build step or API key needed.

```bash
git clone [https://github.com/rafael-arm64/historical-weather-dashboard.git](https://github.com/rafael-arm64/historical-weather-dashboard.git)
cd historical-weather-dashboard
```

Open `index.html` in a browser or serve the folder with something like VS Code Live Server.

## Files

- `index.html`: Temperature view
- `view2.html`: Wind speed view
- `view3.html`: Precipitation probability view
- `script.js`: API fetch, stats math, table rendering, and Chart.js setup
- `style.css`: Background gradient and basic overrides

## Known quirks

- Coordinates are hardcoded to Helsinki (`60.1695, 24.9354`).
- Timestamps are in UTC since no `timezone` parameter is sent to Open-Meteo.
- The wind speed page is labeled `m/s`, though the API request doesn't set `wind_speed_unit=ms`, so Open-Meteo returns values in `km/h`.
- Data re-fetches every 10 minutes, which resets the dropdown back to 24 hours.
