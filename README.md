# Weather App

> A real-time weather app built with vanilla JavaScript — fetching live data from the OpenWeatherMap API and rendering it dynamically without any framework.

## Demo

[▶ Use My Weather App](https://anasqadri-dev.github.io/weather-app/)

---

## Tech Stack

| Technology | Usage |
|---|---|
| HTML5 | Page structure |
| CSS3 | Custom warm card design with responsive layout |
| JavaScript (ES6+) | DOM manipulation, async/await, Fetch API |
| OpenWeatherMap API | Live weather data |

---

## Features

- Search weather by city name
- Displays real-time temperature (°C), humidity, and wind speed
- Dynamic weather icon changes based on condition — Clear, Clouds, Rain, Drizzle, Mist, Snow
- City not found error state handled gracefully
- Search on button click or Enter key press
- Responsive design for mobile and desktop

---

## Project Structure

```
weather-app/
├── images/
│   ├── clear.png
│   ├── clouds.png
│   ├── drizzle.png
│   ├── humidity.png
│   ├── mist.png
│   ├── rain.png
│   ├── search.png
│   ├── snow.png
│   └── wind.png
├── index.html        # Page structure
├── style.css         # Custom warm parchment design
└── script.js         # API calls, DOM updates, event listeners
```

---

## Setup

### 1. Clone the Repository

```bash
git clone https://github.com/anasqadri-dev/weather-app.git
cd weather-app
```

### 2. Get an API Key

- Sign up at [openweathermap.org](https://openweathermap.org/)
- Go to API Keys under your account
- Copy your key

### 3. Add Your API Key

Open `script.js` and replace the key:

```javascript
const apiKey = "YOUR_API_KEY_HERE";
```

### 4. Open

No build step needed. Open `index.html` directly in any browser.

---

## How It Works

1. User types a city name and presses Search or Enter
2. `fetchWeather()` constructs the API URL and calls `fetch()`
3. If the response status is `404`, the error message is shown
4. If successful, the weather data is parsed from the JSON response
5. DOM elements are updated with temperature, humidity, wind speed, and city name
6. The weather icon is selected based on `data.weather[0].main`

---

## API Response Fields Used

| Field | Description |
|---|---|
| `data.name` | City name |
| `data.main.temp` | Temperature in °C |
| `data.main.humidity` | Humidity percentage |
| `data.wind.speed` | Wind speed in km/h |
| `data.weather[0].main` | Weather condition (Clear, Rain, etc.) |

---

## What I Learned

- How `async/await` makes asynchronous code readable — `fetch()` returns a Promise, `await` pauses execution until it resolves, no callback hell
- Why `response.status` matters before calling `response.json()` — a 404 still returns a response, it just does not have valid weather data
- How the DOM works without a framework — `querySelector`, `innerHTML`, and `style.display` are all you need to build dynamic UI
- How event listeners work — `click` on the button, `keyup` filtered to only `Enter` on the input
- Why exposing API keys in frontend JavaScript is a security risk — the key is visible to anyone who opens DevTools

---

## License

MIT