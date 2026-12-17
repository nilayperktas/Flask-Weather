# Flask Weather App

A Python web application that retrieves current conditions and a five-day forecast for a searched city using Open-Meteo geocoding and weather services.

**Stack:** Python, Flask, Requests, HTML, CSS

## Features

- City lookup and search suggestions.
- Current temperature, wind speed, and weather description.
- Five-day forecast with daily minimum and maximum temperatures.
- In-memory time-to-live caching for weather and geocoding requests.
- User-facing handling of invalid city names and unavailable or rate-limited weather services.

## How it works

The Flask application resolves the city name into geographic coordinates, retrieves current or forecast weather data, and renders the results in the web interface.

| Route | Purpose |
|---|---|
| `/` | City-search form and current conditions |
| `/suggest` | City suggestions |
| `/forecast` | Five-day forecast |

## Run locally

```bash
git clone https://github.com/nilayperktas/Flask-Weather.git
cd Flask-Weather
python -m pip install -r requirements.txt
python main.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000). Internet access is required to retrieve live weather data. The application is configured for local development; do not expose its debug server publicly.

## Project structure

| Path | Purpose |
|---|---|
| `app.py` | Flask routes, weather requests, caching, and response handling |
| `main.py` | Local application entry point |
| `templates/` | HTML templates |
| `static/` | Styles and frontend assets |
| `requirements.txt` | Python dependencies |

## Data source

[Open-Meteo](https://open-meteo.com/) — weather and geocoding services.
