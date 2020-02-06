* [Team Details](#Team-Details)
* [Objectives](#Objectives)
* [Features](#Features)
* [Steps](#Steps)
* [Youtube Video](#Youtube-Video)
* [Configuration](#Configuration)
* [Limitations](#Limitations)
* [References](#References)

# Team Details
<table>
    <tr>
        <th>Student</th>
        <th>Email</th>
        <th>Github ID</th>
        <th>Class ID</th>
    </tr>
    <tr>
        <td>Jonathan Wolfe</td>
        <td>jawhf4@mail.umkc.edu</td>
        <td>JAWolfe04</td>
        <td>28</td>
    </tr>
    <tr>
        <td>Bill Yerkes</td>
        <td>wy2n6@mail.umkc.edu</td>
        <td>BillYerkes</td>
        <td>31</td>
    </tr>
</table>

# Objectives
In this lab, the objectives are:
* Create a single page application using bootstrap framework
* The page should have two text fields that takes state code for example: MO or city name: Kansas City.
* Pass those values and display weather details of the city like temperature, wind, pressure, humidity etc.
* Also display the hourly forecast (any 2-3 details from the API) for 5 hours in the city entered
* A good UI is expected.
* For Reference: https://openweathermap.org/api/hourly-forecast

# Features
* Has text input boxes and search button to search for the weather of a city
* Utilizes http://www.zipcodeapi.com to retrieve a list of zip codes for the city and state combination then the first zip code is passed into the weather API
* Utilizes https://openweathermap.org/api to retrieve weather information
* Displays the current weather of the entered city with sky conditions description and icon, temperature, Feels like temperature, humidity and wind all in imperial units.
* Displays a bar graph depicting the current temperatures for the city over the next 24 hours in 3 hours intervals
* Displays the temperature and weather condition icon and time for each 3 hour interval over the next 24 hours
* A new search can be initiated by entering a new city and clicking search
* Returns error message "Unable to connect" if the app cannot connect to the API
* Returns error message "Unable to find entered city" if the entered city is not found in the API
* Only bootstrap was used to format HTML
* Javascript, JQuery and Ajax is used to implement dynamic content

# Steps
### Has text input boxes and search button to search for the weather of a city
### Utilizes http://www.zipcodeapi.com to retrieve a list of zip codes for the city and state combination then the first zip code is passed into the weather API
### Utilizes https://openweathermap.org/api to retrieve weather information
### Displays the current weather of the entered city with sky conditions description and icon, temperature, Feels like temperature, humidity and wind all in imperial units.
### Displays bar graph depicting the current temperatures and weather condition icon and time for each 3 hour interval over the next 24 hours
### A new search can be initiated by entering a new city and clicking search
### Returns error message "Unable to connect" if the app cannot connect to the API
### Returns error message "Unable to find entered city" if the entered city is not found in the API

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/nzFcxE82W30/0.jpg)](https://www.youtube.com/watch?v=nzFcxE82W30)

# Configuration
There are no configurations used in this lab

# Limitations
The limitations of this Weather Application are:
* The application will only return weather from cities in the US
* Only retrieves forecast over the next 24 hours in 3 hour increments
* Does not check for empty, invalid or malicious input

# References
There are no references used in this lab