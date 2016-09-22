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
Making it work! Using the Google Geocoding API and the Dark Sky API we should be able to allow a user to input a zip code and get the current weather data.

You will need to an API key for _both_ services.
  - [Google Geocoding API Key](https://developers.google.com/maps/documentation/geocoding/start)
    - Click on "Get A Key"
    - Select "Create a new Project"
    - Enter a new project name
    - Click "Create and Enable API"
    - Your API key is in the grey box.

  - [Dark Sky API](https://darksky.net/dev/)
    - Click "Sign Up"
    - Register and confirm your email.
    - Log in
    - Your API key is the "Secret Key"

**WARNING - You must use `dataType: jsonp` in your AJAX request or you will get a cross-origin request error.**

#### Tasks and Requirements

  - Allow users to input a zipcode.
  - Access the [Google Geocoding API](https://developers.google.com/maps/documentation/geocoding/start) to convert a zip code into latitude and longitude.
  - Access the [Dark Sky API](https://darksky.net/dev/) to get current weather information.
  - Add and remove weather cards using AJAX.
  - Bonus
    - Allow users to input zipcodes, addresses, cities, and other valid forms of location.
    - Allow users to click on the card to display weekly weather data instead of current.
    - Create a card flipping animation.

## Thursday
Expanding on our app. We're going to implement responsive design. We can test our code by using the Chrome developer tools and changing the size of the view port.

What if we wanted to share our new project with friends and family? Let's implement a Facebook share button too. :)

#### Tasks and Requirements
  - When viewing Weatherly on a mobile device, tablet, or a computer with a small screen, it should still look great. 
  - On a mobile device, each card should fill up the entire screen. A user should be able to vertically scroll through them.
  - Add a Facebook share button to the nav bar that users can click to share the "website" with their friends and family.
  - Bonus
    - When we leave our site and come back, our locations are gone. See if you can figure out how to keep our locations even if we close the website and open it back up. 