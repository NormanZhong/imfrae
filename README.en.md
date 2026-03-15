# Weather Music Page (Open‑Meteo)

[中文](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [Русский](README.ru.md) | [العربية](README.ar.md)

A simple static weather music page powered by Open‑Meteo.
The page switches background images based on current weather (sunny/cloudy/rainy/snowy/night) and shows temperature/humidity/wind speed, with an embedded music player.

## How to run

### 1) Open `index.html` directly
Double-click `index.html` in your file explorer (if your browser allows local file access).

### 2) Use a local server (recommended)
From the project root run:

```powershell
python -m http.server 8000
```

Then visit:

```
http://localhost:8000
```

## Files

- `index.html`: Main page
- `api.txt`: Local mock data (for offline testing)
- `wallhaven-*.jpg/png`: Background images (one per weather theme)

## Image credit

Background images are from wallhaven.cc (`wallhaven-*.jpg/png`); please follow their usage terms or replace them.

## Notes

- Weather data comes from Open‑Meteo (no API key required).
- The page fetches weather data in real time and switches theme based on temperature/humidity/time.
