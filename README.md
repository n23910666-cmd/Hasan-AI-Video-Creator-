<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Weather Dashboard</title>
  <style>
    :root {
      color-scheme: light;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      color: #17233c;
      background: #f2f6fc;
      font-synthesis: none;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      padding: 40px 20px;
      background:
        radial-gradient(ellipse at 10% 5%, #e1edff 0, transparent 38%),
        #f2f6fc;
    }

    main { max-width: 1050px; margin: 0 auto; }

    header, .toolbar, .section-heading, .forecast-heading {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }

    header { margin-bottom: 26px; }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-icon { font-size: 30px; }
    h1 { font-size: 22px; margin: 0; letter-spacing: -0.5px; }
    .subtitle { margin: 4px 0 0; color: #74819a; font-size: 13px; }

    .toolbar { margin-bottom: 20px; }

    form {
      display: flex;
      gap: 8px;
      flex: 1;
      max-width: 580px;
    }

    input, button, select {
      font: inherit;
      border: 0;
      border-radius: 12px;
    }

    input {
      flex: 1;
      min-width: 0;
      padding: 13px 15px;
      background: white;
      box-shadow: 0 3px 14px #253d6410;
      outline: 1px solid #e6ebf3;
    }

    input:focus { outline: 2px solid #6695f7; }

    button, select {
      padding: 12px 15px;
      cursor: pointer;
      background: white;
      color: #30415f;
      box-shadow: 0 3px 14px #253d6410;
      outline: 1px solid #e6ebf3;
    }

    button.primary { color: white; background: #477df4; outline: none; }
    button:hover, select:hover { filter: brightness(.97); }
    button:disabled { opacity: .6; cursor: wait; }

    .card {
      background: #fff;
      border: 1px solid #e8edf5;
      border-radius: 20px;
      box-shadow: 0 8px 30px #253d640b;
    }

    .current {
      padding: 28px;
      display: grid;
      grid-template-columns: 1.15fr .85fr;
      gap: 24px;
      background: linear-gradient(120deg, #fff 30%, #eef4ff);
    }

    .location { color: #74819a; font-size: 14px; }
    .location strong { display: block; color: #17233c; font-size: 22px; margin-bottom: 5px; }
    .current-main { display: flex; align-items: center; gap: 20px; margin-top: 20px; }
    .current-icon { font-size: 76px; line-height: 1; }
    .temperature { font-size: clamp(58px, 9vw, 82px); line-height: 1; font-weight: 650; letter-spacing: -5px; }
    .condition { color: #596983; margin-top: 8px; font-size: 16px; }
    .high-low { color: #8290a7; font-size: 13px; margin-top: 7px; }

    .details {
      align-self: stretch;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }

    .detail {
      padding: 16px;
      border-radius: 15px;
      background: #f7f9fd;
    }

    .detail-label { color: #7d8aa1; font-size: 12px; }
    .detail-value { margin-top: 8px; font-size: 19px; font-weight: 650; }
    .detail-icon { margin-right: 5px; }

    .forecast { margin-top: 24px; padding: 24px; }
    .section-heading { margin-bottom: 18px; }
    h2 { font-size: 17px; margin: 0; }
    .updated { color: #8894a8; font-size: 12px; }

    .forecast-grid {
      display: grid;
      grid-template-columns: repeat(7, minmax(0, 1fr));
      gap: 10px;
    }

    .day {
      padding: 16px 8px;
      text-align: center;
      border-radius: 15px;
      background: #f7f9fd;
    }

    .day-name { font-size: 12px; color: #72809a; }
    .day-icon { font-size: 27px; margin: 12px 0; }
    .day-temps { font-size: 13px; font-weight: 650; white-space: nowrap; }
    .day-low { color: #91a0b6; font-weight: 450; margin-left: 4px; }
    .rain { color: #5584e8; font-size: 11px; margin-top: 8px; }

    .message {
      display: none;
      margin: 12px 0;
      padding: 12px 15px;
      border-radius: 12px;
      color: #8a3c35;
      background: #fff0ed;
      font-size: 14px;
    }

    .loading { opacity: .55; pointer-events: none; }
    footer { text-align: center; color: #99a4b5; font-size: 12px; margin-top: 18px; }

    @media (max-width: 700px) {
      body { padding: 24px 14px; }
      .current { grid-template-columns: 1fr; padding: 22px; }
      .details { grid-template-columns: repeat(2, 1fr); }
      .forecast { padding: 18px 12px; overflow-x: auto; }
      .forecast-grid { min-width: 620px; }
      .toolbar { align-items: stretch; flex-wrap: wrap; }
      form { max-width: none; }
      #locationButton { flex: 1; }
    }

    @media (max-width: 420px) {
      header { align-items: flex-start; }
      .subtitle { max-width: 180px; }
      .current-main { gap: 12px; }
      .current-icon { font-size: 58px; }
      .temperature { font-size: 62px; }
      .updated { display: none; }
    }
  </style>
</head>
<body>
  <main>
    <header>
      <div class="brand">
        <span class="brand-icon" aria-hidden="true">🌤️</span>
        <div>
          <h1>Weather</h1>
          <p class="subtitle">A little forecast for wherever you are</p>
        </div>
      </div>
      <select id="units" aria-label="Temperature units">
        <option value="celsius">°C · km/h</option>
        <option value="fahrenheit">°F · mph</option>
      </select>
    </header>

    <div class="toolbar">
      <form id="searchForm">
        <input id="cityInput" type="search" placeholder="Search a city…" aria-label="City name" />
        <button class="primary" type="submit">Search</button>
      </form>
      <button id="locationButton" type="button">◎ Use my location</button>
    </div>

    <div id="message" class="message" role="alert"></div>

    <section id="weatherContent" class="loading" aria-live="polite">
      <article class="card current">
        <div>
          <div class="location">
            <strong id="place">Loading weather…</strong>
            <span id="date"></span>
          </div>
          <div class="current-main">
            <div class="current-icon" id="currentIcon" aria-hidden="true">⛅</div>
            <div>
              <div class="temperature" id="temperature">--°</div>
              <div class="condition" id="condition">Fetching conditions</div>
              <div class="high-low" id="highLow"></div>
            </div>
          </div>
        </div>
        <div class="details">
          <div class="detail">
            <div class="detail-label"><span class="detail-icon">🌡️</span>Feels like</div>
            <div class="detail-value" id="feelsLike">--°</div>
          </div>
          <div class="detail">
            <div class="detail-label"><span class="detail-icon">💧</span>Humidity</div>
            <div class="detail-value" id="humidity">--%</div>
          </div>
          <div class="detail">
            <div class="detail-label"><span class="detail-icon">💨</span>Wind</div>
            <div class="detail-value" id="wind">--</div>
          </div>
          <div class="detail">
            <div class="detail-label"><span class="detail-icon">🌧️</span>Precipitation</div>
            <div class="detail-value" id="precipitation">--</div>
          </div>
        </div>
      </article>

      <section class="card forecast">
        <div class="section-heading">
          <h2>7-day forecast</h2>
          <span class="updated" id="updated"></span>
        </div>
        <div id="forecast" class="forecast-grid"></div>
      </section>
    </section>

    <footer>Weather data provided by Open-Meteo</footer>
  </main>

  <script>
    const $ = (id) => document.getElementById(id);
    const unitsSelect = $("units");
    const weatherContent = $("weatherContent");
    let currentLocation = { name: "London", latitude: 51.5072, longitude: -0.1276 };

    const weatherTypes = {
      0: ["Clear sky", "☀️"],
      1: ["Mainly clear", "🌤️"],
      2: ["Partly cloudy", "⛅"],
      3: ["Overcast", "☁️"],
      45: ["Fog", "🌫️"],
      48: ["Rime fog", "🌫️"],
      51: ["Light drizzle", "🌦️"],
      53: ["Drizzle", "🌦️"],
      55: ["Heavy drizzle", "🌧️"],
      56: ["Freezing drizzle", "🌧️"],
      57: ["Freezing drizzle", "🌧️"],
      61: ["Light rain", "🌦️"],
      63: ["Rain", "🌧️"],
      65: ["Heavy rain", "🌧️"],
      66: ["Freezing rain", "🌧️"],
      67: ["Freezing rain", "🌧️"],
      71: ["Light snow", "🌨️"],
      73: ["Snow", "🌨️"],
      75: ["Heavy snow", "❄️"],
      77: ["Snow grains", "🌨️"],
      80: ["Rain showers", "🌦️"],
      81: ["Rain showers", "🌧️"],
      82: ["Heavy showers", "⛈️"],
      85: ["Snow showers", "🌨️"],
      86: ["Heavy snow showers", "❄️"],
      95: ["Thunderstorm", "⛈️"],
      96: ["Thunderstorm with hail", "⛈️"],
      99: ["Thunderstorm with hail", "⛈️"]
    };

    function describe(code) {
      return weatherTypes[code] || ["Unknown conditions", "🌡️"];
    }

    function formatNumber(value) {
      return Math.round(value);
    }

    function formatDay(dateString, index) {
      if (index === 0) return "Today";
      const date = new Date(`${dateString}T12:00:00`);
      return new Intl.DateTimeFormat(undefined, { weekday: "short" }).format(date);
    }

    function showMessage(text) {
      $("message").textContent = text;
      $("message").style.display = text ? "block" : "none";
    }

    async function loadWeather() {
      const isFahrenheit = unitsSelect.value === "fahrenheit";
      const params = new URLSearchParams({
        latitude: currentLocation.latitude,
        longitude: currentLocation.longitude,
        current: "temperature_2m,relative_humidity_2m,apparent_temperature,is_day,precipitation,weather_code,wind_speed_10m",
        daily: "weather_code,temperature_2m_max,temperature_2m_min,precipitation_probability_max",
        temperature_unit: isFahrenheit ? "fahrenheit" : "celsius",
        wind_speed_unit: isFahrenheit ? "mph" : "kmh",
        precipitation_unit: isFahrenheit ? "inch" : "mm",
        timezone: "auto",
        forecast_days: "7"
      });

      weatherContent.classList.add("loading");
      showMessage("");

      try {
        const response = await fetch(`https://api.open-meteo.com/v1/forecast?${params}`);
        if (!response.ok) throw new Error("Weather data is temporarily unavailable.");
        const data = await response.json();
        renderWeather(data);
      } catch (error) {
        showMessage(`${error.message} Check your connection and try again.`);
      } finally {
        weatherContent.classList.remove("loading");
      }
    }

    function renderWeather(data) {
      const current = data.current;
      const daily = data.daily;
      const degree = unitsSelect.value === "fahrenheit" ? "°F" : "°C";
      const windUnit = unitsSelect.value === "fahrenheit" ? "mph" : "km/h";
      const precipUnit = unitsSelect.value === "fahrenheit" ? "in" : "mm";
      const [description, icon] = describe(current.weather_code);

      $("place").textContent = currentLocation.name;
      $("date").textContent = new Intl.DateTimeFormat(undefined, {
        weekday: "long", month: "long", day: "numeric"
      }).format(new Date(`${current.time.slice(0, 10)}T12:00:00`));

      $("currentIcon").textContent = current.is_day ? icon : (current.weather_code === 0 ? "🌙" : icon);
      $("temperature").textContent = `${formatNumber(current.temperature_2m)}°`;
      $("condition").textContent = description;
      $("highLow").textContent =
        `H: ${formatNumber(daily.temperature_2m_max[0])}${degree}  ·  L: ${formatNumber(daily.temperature_2m_min[0])}${degree}`;
      $("feelsLike").textContent = `${formatNumber(current.apparent_temperature)}${degree}`;
      $("humidity").textContent = `${current.relative_humidity_2m}%`;
      $("wind").textContent = `${formatNumber(current.wind_speed_10m)} ${windUnit}`;
      $("precipitation").textContent = `${current.precipitation} ${precipUnit}`;
      $("updated").textContent = `Updated ${current.time.slice(11, 16)}`;

      $("forecast").innerHTML = daily.time.map((day, index) => {
        const [dayDescription, dayIcon] = describe(daily.weather_code[index]);
        const rain = daily.precipitation_probability_max[index];
        return `
          <article class="day" title="${dayDescription}">
            <div class="day-name">${formatDay(day, index)}</div>
            <div class="day-icon" aria-hidden="true">${dayIcon}</div>
            <div class="day-temps">
              ${formatNumber(daily.temperature_2m_max[index])}°
              <span class="day-low">${formatNumber(daily.temperature_2m_min[index])}°</span>
            </div>
            <div class="rain">💧 ${rain ?? 0}%</div>
          </article>`;
      }).join("");
    }

    async function searchCity(name) {
      const params = new URLSearchParams({ name, count: "1", language: "en", format: "json" });
      showMessage("");
      try {
        const response = await fetch(`https://geocoding-api.open-meteo.com/v1/search?${params}`);
        if (!response.ok) throw new Error("Could not search for that city.");
        const data = await response.json();
        if (!data.results?.length) throw new Error("City not found. Try another name.");
        const result = data.results[0];
        currentLocation = {
          name: [result.name, result.admin1, result.country].filter(Boolean).join(", "),
          latitude: result.latitude,
          longitude: result.longitude
        };
        await loadWeather();
      } catch (error) {
        showMessage(error.message);
      }
    }

    $("searchForm").addEventListener("submit", (event) => {
      event.preventDefault();
      const city = $("cityInput").value.trim();
      if (city) searchCity(city);
    });

    $("locationButton").addEventListener("click", () => {
      if (!navigator.geolocation) {
        showMessage("Location access is not available in this browser.");
        return;
      }

      navigator.geolocation.getCurrentPosition(
        ({ coords }) => {
          currentLocation = {
            name: "Your location",
            latitude: coords.latitude,
            longitude: coords.longitude
          };
          loadWeather();
        },
        () => showMessage("Couldn't access your location. Check browser permissions and try again.")
      );
    });

    unitsSelect.addEventListener("change", loadWeather);
    loadWeather();
  </script>
</body>
</html>
