# Wheater-app 🌤️

A simple weather application built with HTML, CSS, and JavaScript. It fetches current weather data and displays it in a user-friendly interface.

## 📂 Repository Structure

```
Wheater-app/
├── images/        # Any images, icons, logos, etc.
├── index.html     # Main HTML page
├── style.css      # Styling (CSS)
└── script.js      # JavaScript logic and API calls
```

## 🛠️ Features

* Fetches current weather data (temperature, humidity, description, etc.)
* Displays weather icon / image corresponding to conditions
* Clean and responsive UI
* Simple and lightweight

## ⚙️ How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/RahulDev-01/Wheater-app.git
   ```
2. Navigate into the project folder:

   ```bash
   cd Wheater-app
   ```
3. Open **index.html** in your browser (double-click or use a local server).

## 🔗 External APIs

* The app uses a weather API (e.g. OpenWeatherMap) to fetch live data.

  * You’ll need an API key.
  * In `script.js`, replace the placeholder API key with your own.

## 🧩 Code Highlights

* **script.js** handles:

  * Fetch request to weather API
  * Parsing JSON response
  * Updating the DOM with weather data
  * Handling errors or invalid city names
* **style.css** for responsive layout and styling
* **index.html** contains basic UI structure (form input, weather display area)

## 🚀 Future Improvements

* Add a 5-day forecast view
* Allow geolocation-based weather lookup
* Dark / light theme toggle
* Caching results to reduce API calls
* Better error handling & user feedback
* Add animations for transitions or weather changes

## 📄 License & Attribution

* This project is open source (add your license, e.g. MIT)
* Weather data © [OpenWeatherMap](https://openweathermap.org) (or whichever API you use)
