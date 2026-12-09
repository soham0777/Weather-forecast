<div align="center">

# 🌤️ Weather Forecast

**Type a city, press Enter, and the whole page changes colour with the sky.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Open-00b8d4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://soham0777.github.io/Weather-forecast/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![OpenWeatherMap](https://img.shields.io/badge/API-OpenWeatherMap-EB6E4B?style=for-the-badge)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

<img src="docs/media/demo.gif" width="420" alt="The live app: empty search, then Pune at night with a clear sky on a blue background, then San Francisco with few clouds on a grey background"/>

<sub>Screenshots of the live site, December 2026.</sub>

</div>

---

## ✨ Features

- 🔎 Live conditions for any city: description, temperature (°C), humidity and wind
- 🎨 The background follows the weather: six gradients, picked from the API's condition
- ⌨️ Press **Enter** or click the button
- 🧯 Clear errors: an unknown city says so; a bad key, rate limit or server error says the service failed
- ⚡ No framework, no build step: three static files

## ⚙️ How it works

```mermaid
sequenceDiagram
    actor U as You
    participant P as Page (script.js)
    participant O as OpenWeatherMap
    U->>P: city + Enter
    P->>O: GET /data/2.5/weather?q=<city, URL-encoded>&units=metric
    alt 200 OK
        O-->>P: JSON: name, weather[0], main, wind
        P->>P: pick gradient from weather[0].main
        P-->>U: icon, description, °C, humidity, wind
    else 404
        P-->>U: "City not found"
    else other error
        P-->>U: "Weather service error (status)"
    end
```

### The sky palette

The colours come straight from `getBackgroundByWeather()` in [`script.js`](script.js):

<img src="docs/media/backgrounds.svg" width="100%" alt="Six gradient swatches: clear, clouds, rain, thunderstorm, snow, and other"/>

## 🛠️ Run it locally

```bash
git clone https://github.com/soham0777/Weather-forecast.git
cd Weather-forecast
# open index.html in your browser
```

To use your own key, get a free one from [OpenWeatherMap](https://openweathermap.org/api) and set `apiKey` at the top of `script.js`. A browser app always sends its key to the browser, so use a free-tier key meant for a public demo.

## 📁 Structure

```
Weather-forecast/
├── index.html      ← page layout
├── styles.css      ← glass card, fonts, layout
├── script.js       ← API call, error handling, background logic
└── docs/media/     ← demo GIF and palette
```

## 🔮 Ideas for next

- 5-day forecast from the `/forecast` endpoint
- "Use my location" with the browser's geolocation
- Remember the last city
- °C / °F toggle

---

<div align="center">Made by <a href="https://github.com/soham0777">Soham Kadu</a> · MIT licence</div>
