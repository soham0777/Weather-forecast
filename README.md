<div align="center">

# 🌤️ Weather Forecast

**A clean, responsive weather app: type a city, get live conditions.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Open-00b8d4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://soham0777.github.io/Weather-forecast/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![OpenWeatherMap](https://img.shields.io/badge/API-OpenWeatherMap-EB6E4B?style=for-the-badge)

</div>

---

## ✨ Features

- 🔎 Search weather for any city in the world
- 🌡️ Live conditions from the OpenWeatherMap API (metric units)
- 📱 Responsive layout that works on phone and desktop
- ⚡ No framework and no build step, just static files

## ⚙️ How it works

1. You type a city and press **Enter** or the button.
2. `script.js` calls OpenWeatherMap's current-weather endpoint with the city name URL-encoded, in metric units.
3. A 404 means an unknown city; any other error (bad key, rate limit, server) shows a service message instead.
4. The card shows the icon, description, temperature, humidity and wind, and the page background changes with the sky (clear, clouds, rain, thunderstorm, snow).

## 🚀 Live Demo

👉 **https://soham0777.github.io/Weather-forecast/**

## 🛠️ Run it locally

```bash
git clone https://github.com/soham0777/Weather-forecast.git
cd Weather-forecast
# open index.html in your browser
```

To use your own API key, get a free one from [OpenWeatherMap](https://openweathermap.org/api) and set `apiKey` at the top of `script.js`.

## 📁 Structure

```
Weather-forecast/
├── index.html   # page layout
├── styles.css   # styling
└── script.js    # API call and rendering
```

---

**License:** MIT

<div align="center">Made with ❤️ by <a href="https://github.com/soham0777">Soham Kadu</a></div>
