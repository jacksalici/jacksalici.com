---
title: "Sunny Weather"
pubDate: 2026-04-04
slug: "sunny"
description: "A weather app for optimists: the forecast is always sunny, with an accuracy score that says how much to believe it."
news: "A weather app for brave optimists: always sunny, with an honest accuracy score."
hidden: true
stack: ["Next.js", "React", "TypeScript", "Tailwind CSS", "daisyUI", "Open-Meteo", "Vercel"]
playground:
  link: "https://sunny.jacksalici.com"
  tagline: "It's always sunny, if you don't care about accuracy."
  emoji: "☀️"
  how: "/projects/sunny/"
  howLabel: "What?"
kind: development
---

Sunny Weather is a weather app for optimists. Whatever the sky is doing, it shows a sunny day (or a clear night), always with real temperature, feels-like temperature and wind, plus a five-day forecast. What changes is an accuracy score: the inverse of the day's maximum precipitation probability, so a dry day is shown as "Sunny" with high accuracy and a rainy one as "Sunny with few clouds" with low accuracy. The color of the sun's rays follows the same score, from yellow to blue.

The settings add a positivity bonus, a fixed number of points added to the accuracy, and a randomness temperature, which multiplies it by a random factor for wilder swings. The theme can follow the device or the day/night cycle of the chosen place, and the title above the forecast changes at each visit. A location can be shared as a link that opens directly on it.

The app is built with Next.js and React, styled with Tailwind CSS and daisyUI, and available in English and Italian. Forecasts and location search come from the [Open-Meteo](https://open-meteo.com) API; settings are kept in a cookie and recent places in local storage.
