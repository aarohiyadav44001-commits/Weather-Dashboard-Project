# 🌤 Weather Dashboard

## 📖 About the Project

The **Weather Dashboard** is a simple and interactive web application that provides real-time weather information for any city entered by the user. It is built using **HTML, CSS, and JavaScript** and integrates with the **OpenWeather REST API** to fetch live weather data from the internet.

When a user enters the name of a city and clicks the **Search** button, the application sends a request to the weather API using JavaScript's **Fetch API** along with **async/await** for asynchronous operations. The API returns the weather details in **JSON format**, which the application parses and displays dynamically on the webpage.

The dashboard shows important weather information such as the **city name, country, temperature, humidity, wind speed, and current weather condition**. If the user enters an invalid city name or there is a network issue, the application displays an appropriate error message instead of crashing, providing a smooth user experience.

---

## ✨ Features

* Search weather information for any city.
* Fetch live weather data using the **OpenWeather REST API**.
* Uses the **Fetch API** with **async/await** for asynchronous data retrieval.
* Parses nested **JSON** responses to extract weather details.
* Dynamically updates the webpage without reloading it.
* Displays temperature, humidity, wind speed, and weather description.
* Handles invalid city names and network errors gracefully.
* Simple, responsive, and user-friendly interface.

---

## 🛠 Technologies Used

* **HTML5** – Creates the structure of the web application.
* **CSS3** – Styles the interface and makes it responsive.
* **JavaScript (ES6+)** – Implements the application logic and DOM manipulation.
* **Fetch API** – Sends HTTP requests to retrieve live weather data.
* **Async/Await** – Handles asynchronous operations in a clean and readable way.
* **REST API** – Provides real-time weather information from the OpenWeather service.
* **JSON** – Stores and transfers weather data received from the API.

---

## ⚙️ How It Works

1. The user enters a city name in the search field.
2. JavaScript captures the input and sends a request to the OpenWeather API using the Fetch API.
3. The application waits for the API response using **async/await**.
4. The weather data is received in **JSON format**.
5. JavaScript extracts the required information such as temperature, humidity, wind speed, and weather conditions.
6. The extracted data is displayed dynamically on the webpage.
7. If the request fails or the city name is invalid, an error message is displayed to inform the user.

---

## 🎯 Project Objective

The main objective of this project is to demonstrate how JavaScript can communicate with a **RESTful API** to fetch real-time data, process **JSON** responses, and dynamically update the user interface. It also showcases the use of **asynchronous programming**, **DOM manipulation**, and **error handling** to build a practical and interactive web application.
