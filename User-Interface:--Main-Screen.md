The user interface packs as much as possible onto a 10" HDMI screen in an intuitive human readable format.  Gauges and dials are used on the main screen.  The rain and snow data is displayed in both tabular format and graphical format.  I tried various graphical formats until I got what I believe is a format that packs as much information into a simple to read and understand format.  

![Main Screen](MainScreen.png)

At the top of the screen is an Alert button.  If this button is highlighted, A NOAA alert for your area is present with the color denoting the severity.  The area or zone is currently hardcoded in the NOAAForecastJSON.java file.  This capability is currently a work in progress.  Next to this button and below the button are the Davis provided forecast text and icon that are displayed on the console.  

Below the forecast section are the pressure, wind speed and wind direction dials.  All dials and gauges have min/max/avg values that are controlled by the Min/Max value set on the main menu.  You can display hourly/daily/monthly/yearly values.  The Davis format saves daily/monthly/yearly values in their flat file format.  I added the hourly option for the wind direction dial as the wind direction can change drastically within a given hour.  

Below the pressure and wind dials are the temperature, humidity and solar gauges.  You will notice that I have added to my basic setup the Davis solar radiation sensor as well as a remote temperature sensor in my greenhouse.  This software can easily be modified if you have different sensors such as the Davis UV sensor.  

At the bottom of the page is a 24 hour timeline showing the sun and moon rise/set times in an easy to understand graphical representation.  Notice that I have used Civil dawn and dusk times.  On the right are a series of values that are best shown as numeric values.  These include the various sun/moon rise/set times along with the rain values and miscellaneous temperature values.


