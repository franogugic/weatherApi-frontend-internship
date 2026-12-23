# Weather App Frontend

Frontend for a weather application, built during my internship at DiplomatTech.
The backend is in [weatherAPI-internship](https://github.com/franogugic/weatherAPI-internship).

## Features

- Dashboard with widgets the user can arrange
- Hourly and daily forecast, with charts
- Map with available and favorite locations
- AI chat for weather questions
- Unit settings, and Croatian and English language
- Location management for admins

## Tech stack

React, TypeScript, Vite, Tailwind CSS, Zustand, Chart.js, Google Maps, i18next

## Run

You need Node.js and the [backend](https://github.com/franogugic/weatherAPI-internship) running.

Create a `.env` file:

```
VITE_API_BASE_URL=http://localhost:5001/api
VITE_GOOGLE_MAPS_API_KEY=your-key
```

Then:

```bash
npm install
npm run dev
```

The app runs on http://localhost:5173. The map needs a Google Maps API key.
