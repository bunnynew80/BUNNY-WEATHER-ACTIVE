# Weather Info API 🌤️

One Call API 3.0 powered weather API — deployed on Vercel.

## Deploy Steps

### 1. Install Vercel CLI
```
npm install -g vercel
```

### 2. Login to Vercel
```
vercel login
```

### 3. Set API Key as Secret
```
vercel env add WEATHER_API_KEY
```
Jab poochhe toh apni OpenWeatherMap API key daalo.

### 4. Deploy
```
vercel deploy --prod
```

## Endpoints

| Endpoint | Example |
|---|---|
| City se | `/weather?city=Karachi` |
| Coordinates se | `/weather?lat=24.86&lon=67.01` |

## Example Response

```json
{
  "status": "success",
  "city": "Karachi",
  "country": "PK",
  "current": {
    "temperature": 32.5,
    "feels_like": 35.2,
    "humidity": 65,
    "condition": "Clouds",
    "description": "scattered clouds"
  },
  "today": {
    "temp_min": 28.0,
    "temp_max": 35.0
  },
  "hourly_forecast": [...],
  "daily_forecast": [...]
}
```
