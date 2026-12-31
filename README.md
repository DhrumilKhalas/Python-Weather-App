# Weather App (Python, Tkinter)

A desktop **weather app** built with **Tkinter**. Type a city name and click search to see its current **local time and date** and live **weather** from the **OpenWeatherMap API**: temperature, condition, wind speed, humidity, description and pressure.

## How it works

1. **Geocoding:** `geopy`'s `Nominatim` converts the city name into latitude and longitude, and shows a "City not found!" message if it can't.
2. **Local time:** `timezonefinder` finds the city's time zone from its coordinates, and `pytz` with `datetime` shows the current local time and date there.
3. **Weather data:** `requests` calls the OpenWeatherMap current weather endpoint in metric units and reads temperature, condition, description, pressure, humidity and wind speed from the JSON response.
4. **Display:** Tkinter labels on a fixed 900 × 500 window show the results, with a search bar, logo and an information panel built from the included images.
5. **Errors:** invalid input or API problems show an "Invalid Entry!" message box instead of crashing.

## Tech stack

Python, Tkinter, OpenWeatherMap API, requests, geopy, timezonefinder, pytz

## How to run

1. Get a free API key from [OpenWeatherMap](https://openweathermap.org/api).
2. Install the dependencies:

```bash
pip install requests geopy timezonefinder pytz
```

3. In `Weather.py`, replace `<YOUR_API_KEY_HERE>` in the `api` URL (line 38) with your key.
4. Run the app from the project folder, so it can find the image files:

```bash
python Weather.py
```

## Files

| File | Description |
|---|---|
| `Weather.py` | The full app: GUI layout, geocoding, time zone lookup and API call |
| `search.png`, `search_icon.png`, `logo.png`, `box.png` | Images for the search bar, search button, logo and bottom information panel |
