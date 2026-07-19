# Simple Weather Checker

A simple Python command-line tool that fetches real-time weather data for any city using the OpenWeatherMap API.

## Features
- Fetches live temperature, humidity, wind speed, and weather conditions
- Uses environment variables to keep your API key secure
- Works for any city worldwide

## Setup

1. Clone this repository
```bash
git clone https://github.com/kuntisarki501-netizen/simple-weather-checker.git
cd simple-weather-checker
```

2. Install dependencies
```bash
pip install -r requirements.txt
```

3. Get a free API key from [OpenWeatherMap](https://openweathermap.org/api)

4. Create a `.env` file in the project root and add your key:
5. Run the script
```bash
python weather.py
```

## Example Output
Weather in Kathmandu:
Condition: light rain
Temperature: 21°C (feels like 22°C)
Humidity: 92%
Wind speed: 0.58 m/s

## Tech Stack
- Python
- OpenWeatherMap API
- python-dotenv
