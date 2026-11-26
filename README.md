<div align="center">

# 🌤️ Lab Week 7: PanPan Weather

**An Android weather app that searches a city and shows its current weather from the OpenWeatherMap API.**

![Kotlin](https://img.shields.io/badge/kotlin-%237F52FF.svg?style=flat&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat&logo=jetpackcompose&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)

</div>

> Week 7 lab at **Universitas Ciputra Surabaya** · Oct – Nov 2025

## Features

- Search the current weather by city name
- Temperature, condition and icon, feels-like temperature, humidity, wind, rainfall, pressure, cloudiness, sunrise, and sunset
- Separate views for the start screen, results, and errors (for example, an unknown city)

## Tech Stack

Kotlin · Jetpack Compose (Material 3) · MVVM · Retrofit and Gson · Coil · [OpenWeatherMap Current Weather API](https://openweathermap.org/current) · min SDK 28

## Running

1. Get a free API key from [OpenWeatherMap](https://home.openweathermap.org/api_keys).
2. Put your key in `apiKey` inside `data/repository/WeatherRepository.kt`.
3. Open the project in Android Studio and run it on an emulator or device.

## Project Structure

```text
app/src/main/java/com/wesley/lab_week7/
├── data/
│   ├── container/   # Retrofit setup
│   ├── service/     # API interface
│   ├── repository/  # Maps the API response to the UI model
│   └── dto/         # API response classes
└── ui/
    ├── model/       # PanPanWeather UI model
    ├── view/        # Home, success, error, and detail card views
    └── viewmodel/   # WeatherViewModel
```
