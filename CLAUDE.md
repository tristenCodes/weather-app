# CLAUDE.md — Weather App

This file provides context for AI assistants working in this repository.

## Project Overview

A single-page weather application built with vanilla JavaScript and Webpack. It fetches 7-day weather forecasts from [WeatherAPI.com](https://www.weatherapi.com) and displays current temperature alongside average daily temperatures for the week.

## Repository Structure

```
weather-app/
├── src/
│   ├── index.js       # Entry point; wires up DOM events and orchestrates modules
│   ├── weather.js     # Weather class; handles API calls and data transformation
│   ├── display.js     # Display controller; all DOM mutation lives here
│   └── style.less     # LESS stylesheet (compiled by Webpack)
├── dist/
│   └── index.html     # Static HTML shell served by the dev server
├── webpack.config.js  # Webpack 5 config (entry, output, loaders, dev server)
├── .babelrc           # Babel preset-env config (modules: false for Webpack tree-shaking)
├── .eslintrc.json     # ESLint Standard config for browser/ES2021
├── package.json       # npm scripts and dependency manifest
└── README.md          # Brief project description
```

## Technology Stack

| Layer | Tool |
|---|---|
| Language | JavaScript ES6+ |
| Bundler | Webpack 5 |
| Transpiler | Babel 7 (`@babel/preset-env`) |
| Styling | LESS 4 (via `less-loader`) |
| Linter | ESLint 8 with `eslint-config-standard` |
| Dev server | `webpack-dev-server` 4 |
| CSS reset | `normalize.css` |
| External API | [WeatherAPI.com](https://www.weatherapi.com) free tier |

## Development Commands

```bash
# Install dependencies
npm install

# Start the development server (opens browser automatically)
npm run server

# Lint the codebase
npx eslint src/

# Build (output goes to dist/bundle.js) — no dedicated build script;
# Webpack runs in development mode via the dev server
npx webpack
```

> **Note:** There is no `build` or `start` npm script. `npm run server` is the only workflow entry point.
> `npm test` is a placeholder and exits with an error — no test framework is configured.

## Module Responsibilities

### `src/weather.js` — `Weather` class

The sole source of truth for weather data.

- **Constructor** sets `apikey`, default city (`Nashville`), constructs the API URL, and initializes `daysOfWeek: []` and `currentTemp: ''`.
- **`updateCity(city)`** — updates `this.city` and regenerates `this.weatherLink`.
- **`getWeatherData(city)`** — async method that:
  1. Calls `updateCity(city)`.
  2. Resets `this.daysOfWeek` to `[]` before each fetch (prevents array growing beyond 7 entries on repeated searches).
  3. Fetches `this.weatherLink` and parses the JSON response.
  4. Sets `this.currentTemp` from `weatherData.current.temp_f`.
  5. Maps `weatherData.forecast.forecastday` into `{ date, dayTemp, dayOfWeek }` objects pushed into `this.daysOfWeek`.
  6. `dayOfWeek` is derived as a 3-letter uppercase abbreviation via `new Date(day.date).toString().substr(0, 3).toUpperCase()`.

**Data shape stored on the instance:**
```js
weather.currentTemp  // number — current temp in °F
weather.daysOfWeek   // array[7] of { date: Date, dayTemp: number, dayOfWeek: string }
```

### `src/display.js` — `displayController` (IIFE / revealing module)

Handles all DOM reads and writes. Exported as a singleton object.

- **`updateWeatherCity(city)`** — sets `.weather-card__city` innerHTML.
- **`updateWeekWeather(weather)`** — accepts the `Weather` instance:
  - Renders `weather.currentTemp` into `#current_temp`.
  - Iterates over `.weekday` elements (day labels) and `.weekday_temp` elements (day temps), populating them from `weather.daysOfWeek`.

DOM selectors used (must exist in `dist/index.html`):
- `#submit_search` — search trigger button
- `#input_search` — city text input
- `.weather-card__city` — city name display
- `#current_temp` — current temperature display
- `.weekday` (NodeList, 7 elements) — day-of-week labels
- `.weekday_temp` (NodeList, 7 elements) — per-day temperature values

### `src/index.js` — Orchestrator

- Instantiates `Weather` and queries DOM controls.
- Attaches a `click` event listener on `#submit_search` that:
  1. Calls `weather.getWeatherData(searchField.value)` (awaited, wrapped in try/catch).
  2. Calls `displayController.updateWeekWeather(weather)`.
  3. Calls `displayController.updateWeatherCity(searchField.value)`.

### `src/style.less`

LESS stylesheet compiled by Webpack. Imported directly in `index.js` so Webpack processes it. `normalize.css` is also `require()`d in `index.js` to ensure it is bundled.

## Webpack Configuration

- **Entry:** `src/index.js`
- **Output:** `dist/bundle.js` (development mode, unminified)
- **Dev server static root:** `./dist` (serves `dist/index.html`)
- **Loaders:**
  - `.js` → `babel-loader` (excludes `node_modules`)
  - `.less` → `style-loader` → `css-loader` → `less-loader`
  - `.css` → `css-loader` → `less-loader`

## Code Conventions

- **ESLint Standard** is enforced — run `npx eslint src/` before committing.
- **ES6 modules** (`import`/`export`) throughout; Babel handles transpilation.
- **`modules: false`** in `.babelrc` lets Webpack manage module bundling for tree-shaking.
- **camelCase** for variables and functions; **PascalCase** for classes.
- **2-space indentation.**
- **Async/await** with `try/catch` for all fetch operations.
- **No framework** — vanilla JS only; do not introduce React, Vue, etc. without discussion.
- Avoid adding dependencies to `dependencies` that are really build-time tools; loaders belong in `devDependencies` (note: current `package.json` places loaders in `dependencies` — do not change this without understanding the impact).

## External API

**WeatherAPI.com forecast endpoint:**
```
GET http://api.weatherapi.com/v1/forecast.json
  ?key=<apikey>
  &q=<city>
  &days=7
  &aqi=no
  &alerts=yes
```

**Response fields consumed by the app:**
```json
{
  "current": { "temp_f": 72.1 },
  "forecast": {
    "forecastday": [
      { "date": "2024-01-15", "day": { "avgtemp_f": 68.4 } }
    ]
  }
}
```

## Known Issues and Gotchas

1. **Hardcoded API key** — `weather.js:3` embeds the WeatherAPI key directly in source. Do not commit real secrets here; use environment variables or a `.env` file if the key needs to change.

2. **No tests** — `npm test` is a stub that exits 1. There is no test framework installed. Do not assume tests pass; verify behavior manually via `npm run server`.

3. **Debug `console.log` calls remain** — `index.js:10`, `weather.js:26`, `weather.js:39`, `display.js:23`. These are not errors but should be cleaned up before any production release.

4. **`dist/` is partially gitignored** — `dist/*` is ignored except `dist/index.html`. Never commit generated `dist/bundle.js`.

5. **Fixed-width layout** — the UI is designed for a specific viewport width. There is no responsive/mobile breakpoint handling.

6. **Temperature unit** — all temperatures are Fahrenheit only. There is no unit toggle.

7. **No error UI** — API or network errors are caught in `index.js` and logged to the console only; the user sees no feedback on failure.

8. **Date parsing offset risk** — `new Date(day.date)` where `day.date` is a `YYYY-MM-DD` string without a timezone suffix is parsed as UTC midnight, which can shift the displayed day name by one day depending on the user's local timezone.

## Git Workflow

- Default branch: `master` (local); `main` on origin.
- Commit signing is enabled via SSH key.
- Keep commits focused and descriptive.
- Do not commit `node_modules/`, `dist/bundle.js`, or `.cache/`.
