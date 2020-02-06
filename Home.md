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
To utilize bootstrap and jquery, the libraries are downloaded from a Content Devlivery Network. In addition, the javascripts are stored in a separate file and linked in the head.
```html
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.4.1/css/bootstrap.min.css">`
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>`
<script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.16.0/umd/popper.min.js"></script>`
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/4.4.1/js/bootstrap.min.js"></script>`
<script src="js/jsFunctions.js"></script>
```
The body of the HTML doc creates the text fields and button. In addition, these inputs are formatted using Bootstrap classes. These controls are called in the javascripts to provide the dynamic content.
```html
<body>
    <div class="container pt-3">
        <h1 class="text-center">Weather App</h1>

        <p class="pt-2">Please enter the desired city name and state two letter
            abbreviation to retrieve the weather for that area.</p>

        <!--Dividing the inputs and weather into rows provides better resizing-->
        <div class="row form-inline">
            <label for="city" class="pr-2">City</label>
            <input type="text" class="form-control mr-2" id="city" placeholder="City"></input>
            <label for="state" class="pr-2">State</label>
            <input type="text" class="form-control mr-2" id="state" placeholder="State"></input>
            <button type="button" class="btn btn-primary" id="searchBtn">Search</button>
        </div>
        <div class="row">
            <!--Canvas will be resized and drawn at runtime showing the weather for the location-->
            <canvas class="mt-4" id="weatherCanvas"></canvas>
        </div>
    </div>
</body>
```
This code creates the following display and controls.
![Begin Weather App](https://github.com/JAWolfe04/CS5551-Lab-2/blob/master/documentation/Start%20Page.png)
### Utilizes http://www.zipcodeapi.com to retrieve a list of zip codes for the city and state combination then the first zip code is passed into the weather API
After the document is fully loaded, an event is attached to the search button to trigger the dynamic content.
```javascript
$(function(){
    $("#searchBtn").click(createWeatherDisplay);
});
```
After the search button is clicked the createWeatherDisplay function is called and the canvas is initialized and the zip codes are looked up from the API. The values of the 2 text fields are passed to the API and a list of zip codes are returned, where the first zip code is stored and passed to the weather app later. If the API fails, an error is thrown and a function for error handling is called.
```javascript
function createWeatherDisplay() {
    // Init Variables
    let zipcode = 0;
    let canvas = document.getElementById("weatherCanvas");
    let graphStart = 0;

    //Resize canvas
    let canvasWidth = 800;
    let canvasHeight = 525;
    canvas.setAttribute("width", canvasWidth.toString());
    canvas.setAttribute("height", canvasHeight.toString());

    $.get("http://www.zipcodeapi.com/rest/js-nug0wEQ89nSjXIoOJ1FG6VJFf2j7u30ZQUC5MlwdDj9DKHz8FBXiw9sPmk2uJW7r/city-zips.json/"
        + $("#city").val() + "/" + $("#state").val(),
        function( data ) {
            zipcode = data.zip_codes[0];
        }, "json" )
        .fail(errorAlert)
        .done(function(){
```
### Utilizes https://openweathermap.org/api to retrieve weather information
After a zip code for the entered city is found, it is passed into the weather API to retrieve the current weather and forecast for the next 24 hours and functions are called for drawing the current weather to the canvas and draw the forecast.
```javascript
$.get("http://api.openweathermap.org/data/2.5/weather?zip=" + zipcode +
    ",US&units=imperial&APPID=fc52e8acb25601f279518cf1b7df54fc",
    function( data ) {
        graphStart = drawCurrentWeather(canvas, data);
    }, "json" )
    .fail(errorAlert)
    .done(function(){
        //Load and draw next 24 hour forecast
        $.get("http://api.openweathermap.org/data/2.5/forecast?zip=" + zipcode +
            ",US&units=imperial&APPID=fc52e8acb25601f279518cf1b7df54fc",
            function( data ) {
                drawForecast(canvas, data.list, graphStart);
            }, "json" )
            //Error check in the event the connection is lost between
            // making the second api call or another unexpected error
            .fail(errorAlert);
    });
```
### Displays the current weather of the entered city with sky conditions description and icon, temperature, Feels like temperature, humidity and wind all in imperial units.
Once the current weather information is retrieved, it is drawn onto the canvas by calling the drawCurrentWeather function. The first section of the function initialized the variables that determine the positioning of items onto the canvas and retrieves the context of the canvas. 
```javascript
let locFontSize = 35;
let tempFontSize = 50;
let defaultFontSize = 25;
let iconHalfSize = 50;
let rightColX = 500;
let spaceSize = 5;
let topMargin = 10;
let secondRowY = locFontSize + tempFontSize + topMargin;
let secRowSecColY = locFontSize + defaultFontSize + topMargin;
let thirdRowY = secondRowY + defaultFontSize + spaceSize;
let context = canvas.getContext("2d");
```
The next segment of the function displays the name and state of the displayed weather info. The name of the city is obtained from the json returned from the API, but the state name must be used from the user input because the weather json does not contain the state info.
```javascript
context.font = locFontSize +"px Arial";
context.fillText(curWeather.name + ", " + $("#state").val(), 0, locFontSize);
```
Next, the icon of the current weather and the text of the current temperature in Fahrenheit are drawn to the canvas. The image is retrieved from openweathermap.org using the info from the returned json. Once the image is obtained, the image and temperature are drawn. The placement of the image required adjusting to place the center of the image where it is expected to be.
```javascript
let curWeatherImg = new Image();
curWeatherImg.src = "https://openweathermap.org/img/wn/" + curWeather.weather[0].icon + "@2x.png";
curWeatherImg.onload = function() {
   // Tweaked image position for it to look centered
   context.drawImage(curWeatherImg, -15, secondRowY - iconHalfSize - 20);

   context.font = tempFontSize + "px Arial";
   context.fillText(parseFloat(curWeather.main.temp).toFixed(0) + "°F",
        curWeatherImg.width, secondRowY);
}
```
The description of the sky, wind-chill, humidity and wind speed are the next elements to be drawn onto the canvas.
```javascript
context.font = defaultFontSize + "px Arial";
context.fillText(curWeather.weather[0].main, 5, thirdRowY);

context.fillText("Feels like " + parseFloat(curWeather.main.feels_like).toFixed(0)
   + "°F", rightColX, secRowSecColY);

context.fillText("Humidity " + curWeather.main.humidity + "%", rightColX,
   secRowSecColY + defaultFontSize + spaceSize);

context.fillText("Wind " + parseFloat(curWeather.wind.speed).toFixed(0) +
   " mph", rightColX, secRowSecColY + (defaultFontSize +  spaceSize) * 2);
```
Finally, the last section of this function returns the position of lowest point of text to determine where the graph can begin. Since the last sections are displayed in 2 independent columns, the lowest of the two must be returned.
```javascript
let leftBottom = thirdRowY;
let rightBottom = secRowSecColY + (defaultFontSize +  spaceSize) * 2;
return leftBottom > rightBottom ? leftBottom : rightBottom;
```
The resulting display of the drawCurrentWeather function is shown below.
![Current Weather Display](https://github.com/JAWolfe04/CS5551-Lab-2/blob/master/documentation/KCMO%20Current.png)
### Displays bar graph depicting the current temperatures and weather condition icon and time for each 3 hour interval over the next 24 hours
The first section of the drawForecast function sets the variables that are used to determine the position of the elements to the canvas and get the canvas context. The variables determine the spacing between each 3 hour segment info horizontally (hourlyWidthSpace); the placement, height and width of each bar in the bar graph (graphBottomY, graphMargins, barLeft and barRight); the position of the time text vertically (timeBottomY); and the temperature and icon placement for each time segment vertically(hourlyTempY).
```javascript
let context = canvas.getContext("2d");
let hourlyWidthSpace = 100;
let graphBottomY = canvas.height - 100;
let timeBottomY = canvas.height - 75;
let hourlyTempY = canvas.height;
let graphMargins = 25;
let barLeft = 13;
let barRight = barLeft + 25;
```
The next section calculates the minimum and maximum heights of the bars in the bar graph and the multiplier to scale each temperature within the graph.
```javascript
let tempArray = [];
for (let i = 0; i < 8; ++i)
    tempArray.push(parseFloat(hourly[i].main.temp).toFixed(0));
let lowestTemp = Math.min(...tempArray);
//tempMulti is the percent of the graph's height that each temp is multiplied
let tempMulti = (graphTopY + 10 + graphMargins) / (Math.max(...tempArray) - lowestTemp);
```
The last sections loop through the next 8 3 hour segments and draw the obtained info to the canvas.
The first section of the loop draws a bar for the temperature for that 3 hour segment. The color of the bar is determined by the temperature, if the temperature is below 45 degrees then it is blue, otherwise it is orange.
```javascript
let hourTemp = tempArray[i];
let barHeight = (hourTemp - lowestTemp) * tempMulti;
// From the bottom of the graph, remove the minimum margin
// then remove the bar height to find the top of each bar
let hourTempTop = (graphBottomY - graphMargins) - barHeight;
context.beginPath();
context.moveTo((i * hourlyWidthSpace) + barLeft, graphBottomY);
context.lineTo((i * hourlyWidthSpace) + barLeft, hourTempTop);
context.lineTo((i * hourlyWidthSpace) + barRight, hourTempTop);
context.lineTo((i * hourlyWidthSpace) + barRight, graphBottomY);
context.closePath();
context.stroke();
//Using 45 as a midpoint for temperature where less than 45 degrees is cold/blue
//and above is warm/orange
context.fillStyle = hourTemp > 45 ? "rgb(255, 150, 0)" : "rgb(0, 150, 255)";
context.fill();
```
The last section draws the time, weather icon and temperature for each 3 hour segment. The fill color must be set back to black otherwise the text will be the color of its corresponding bar.
```javascript
//Return text to default black color
context.fillStyle = "black";

//Time in the json is in unix epoch in seconds and must be converted to milliseconds
let hourTime = new Date(parseInt(hourly[i].dt) * 1000);
context.font = "25px Arial";
context.fillText(hourTime.toLocaleString("en-US",
    {hour:'numeric', hour12:true}), i * hourlyWidthSpace, timeBottomY);

let hourWeatherImg = new Image();
hourWeatherImg.src = "https://openweathermap.org/img/wn/" + hourly[i].weather[0].icon + ".png";
hourWeatherImg.onload = function() { context.drawImage(hourWeatherImg,
    i * hourlyWidthSpace, timeBottomY); };

context.fillText(hourTemp + "°F", i * hourlyWidthSpace, hourlyTempY);
```
The display of the drawForecast function is shown below.
![Forecast Display](https://github.com/JAWolfe04/CS5551-Lab-2/blob/master/documentation/KCMO%20Forecast.png)

The full application is shown below.
![Full App Display](https://github.com/JAWolfe04/CS5551-Lab-2/blob/master/documentation/KCMO%20Result%20Full.png)
### A new search can be initiated by entering a new city and clicking search
Clicking the search button again, starts another API call without refreshing the page and redraws the canvas. If the contents of the input texts are changed to another valid city like New York, NY, the weather for New York will be displayed.
![New York Weather](https://github.com/JAWolfe04/CS5551-Lab-2/blob/master/documentation/NY%20Result%20Full.png)
### Returns error message "Unable to connect" if the app cannot connect to the API
When the APIs throws an error, the errorAlert function checks if the error is due to a lack of connection and returns the appropriate error message.
```javascript
function errorAlert(xhr) {
    alert(xhr.readyState == 4 ? "Unable to find entered city" : "Unable to connect");
}
```
![Disconnected Attempt](https://github.com/JAWolfe04/CS5551-Lab-2/blob/master/documentation/Disconnected%20Attempt.png)

### Returns error message "Unable to find entered city" if the entered city is not found in the API
If the connection was successful but an error is still thrown, then it is assumed that it was due to being unable to find the city as the code above implements.
![Unable to find city](https://github.com/JAWolfe04/CS5551-Lab-2/blob/master/documentation/Invalid%20Input.png)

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