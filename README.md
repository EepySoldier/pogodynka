# Pogodynka

Type in a city and see the current weather plus a 5-day forecast.

Live here: https://pogodynka-two.vercel.app/

<img width="786" height="536" alt="image" src="https://github.com/user-attachments/assets/7015c4c3-9ba4-4ad3-b46b-1b9466c6bfd1" />

<img width="809" height="716" alt="image" src="https://github.com/user-attachments/assets/0c5f2888-e8e5-454c-a11a-7259a094e696" />

## Features

- searches by city name, and if several places match (e.g. Warsaw in Poland and in Ohio), lets you pick one
- "Use my location"
- °C / °F toggle
- loading skeleton, error handling, custom 404 page
- a few tests in Vitest

Data comes from [Open-Meteo](https://open-meteo.com/), which is free and needs no API key.

## Stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind 4, Vitest, Vercel.

## Running locally

​```bash
git clone https://github.com/EepySoldier/pogodynka.git
cd pogodynka
npm install
npm run dev
​```

Tests: `npm test`.

## Technical decisions

- **State in the URL**: nothing is lost on refresh, and you can send someone a link
- **Weather is fetched by server components**: the server fetches the data, so less JS is sent to the browser, and Suspense shows a loading skeleton in the meantime
- **Fetch timeout**: the request is aborted after 8 s, so a hanging API can't block the page indefinitely
- **Cache**: the forecast doesn't change every minute anyway, so a delay of a few minutes doesn't matter, and when many people visit the same location I don't hit the API every time.

  <img width="514" height="395" alt="image" src="https://github.com/user-attachments/assets/5554b6a9-631c-4813-88e6-b98b08046880" />
