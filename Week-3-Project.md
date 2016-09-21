# Week 3 Project - Weatherly

## Introduction
Weatherly is a web app to get the weather for user-defined locations. We'll be using jQuery, Bootstrap, AJAX, third party APIs (Forecast.io and Google Maps API), and Heroku. This weather application will accept a zip code or city and state from user input, then display weather information for that location in a card (examples of cards are below). There will be a set of specific tasks you should be able to complete by the end of each day, but don't worry about getting everything done during the week. This project will be due next Monday, September 26th.

Examples of card design:
  - [Weather Timeline - Android App](https://play.google.com/store/apps/details?id=com.samruston.weather&hl=en)
  - [Minimeteo - iOS App](http://thenextweb.com/apple/2012/06/08/minimeteo-a-really-slick-and-minimal-weather-app-for-your-ipad/)

## Tuesday
Create the layout webpage using fake data for locations and weather. This is just a proof of concept! We'll add functionality tomorrow.

Here is some inspiration. [Weather App Designs](http://www.hongkiat.com/blog/weather-app-design/)<br>
You can also just google "Weather Apps"! [Google: Weather Apps](https://www.google.com/search?q=weather+app&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjhuOb7oZ7PAhWLJiYKHTREC_0Q_AUICigD&biw=1920&bih=1006)

#### Tasks and Requirements

  - Your page should be able to display the following information for more than one location using cards.
    - Current Temperature
    - City, State
    - Max Temp for the day
    - Min Temp for the day
    - Rain % for the day
  - You must take advantage of the Bootstrap's grid layout for your cards.
  - You should implement a navigation bar that uses Bootstrap.
  - Bonus
    - Use Bootstrap's glpyhicons to create a + button for users to, eventually, add additional locations.
    - Use stock images to display the current weather for a location as the background to the card. If it's sunny, have the be a picture of a clear day. You might need an overlay on the image to make the information readable!

## Wednesday
Implement API calls to dynamically assign weather information for the areas listed on the cards you made Tuesday. This is the beginning of adding functionality to the page layout you designed yesterday.

#### Tasks and Requirements
  - Your page should call for information from the [Dark Sky API](https://darksky.net/dev/) and the [Google Geocoding API](https://developers.google.com/maps/documentation/geocoding/start) using AJAX and jSON. You should be able to pull the following information from these APIs
    - Longitude and Latitude of the entered Zip Code
    - The current weather state description
    - The current temperature
    - A summary of the current weather state
    - The daily high and low temperatures
    - The chance of precipitation for the day
  - Take advantage of the weather state description information to change the background on your cards based on the current weather conditions
  - Bonus
    - Parse the entered zip code through the Google Geocoding API and have it displayed as the City and State instead