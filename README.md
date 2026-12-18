# Block Explorer

A map based field guide that turns a neighborhood search into local insights and a geography quiz.

**Google Maps Platform · Gemini · React · TypeScript**

![Block Explorer showing the city search, featured destinations and a Google map](preview.jpg)

I designed Block Explorer around a single question. What would you notice about a neighborhood if you could explore it before you arrived?

Search for a city or use a featured destination. The app uses geocoding to position the map, then requests local insights and quiz questions. Hyperlocal mode uses nearby places to make the questions more specific.

## Run locally

Use Node.js 24 and npm. From the project folder run

```sh
npm ci
npm run dev
```

Open the local address shown in the terminal. Run `npm run build` to check the production build.

This screenshot shows the configured AI Studio preview. For local use, set VITE_GOOGLE_MAPS_API_KEY for the browser map and GOOGLE_MAPS_API_KEY and GEMINI_API_KEY on the server. Use separate restricted keys. Live features depend on available quota and may incur charges.

Sue Fernandez Rivera · DevFest 2026 · Built with Google AI Studio
