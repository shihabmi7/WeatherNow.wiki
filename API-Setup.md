# API Setup

This app fetches weather data from **OpenWeatherMap**.

## 🗝️ Step 1: Get API Key
- Go to [https://openweathermap.org/api](https://openweathermap.org/api)
- Sign up and generate a free key

## ⚙️ Step 2: Add to Project
- Use `BuildConfig` or `local.properties` to inject the key
- Use it in the Retrofit interface as a query param

```kotlin
@GET("weather")
suspend fun getCurrentWeather(
    @Query("q") city: String,
    @Query("appid") apiKey: String
): WeatherResponse
