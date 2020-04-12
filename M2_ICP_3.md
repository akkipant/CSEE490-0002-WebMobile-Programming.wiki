# Introduction
In this ICP we learned to do API calls and do URL intent.

# Objective
Here is the list of Questions:
1.	Follow all the three TODO instructions in the QueryUtils.javafile and two more TODO instructions in the EarthquakeActivity.java file and AndroidManifest.xmlto complete the functionality.

# Approach/ Methodology

## TODO 1, 2, 3

### Code
![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_3/EarthquakeApp/Documentation/Q1_Code.png?raw=true)

### Brief Explanation
1.	First creating a URL object with requestUrl.
2.	Next, make the request and save the JSON response for parsing.
3.	Making a JSON object and extracting the required information to display to the user.

## TODO 4

### Code
![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_3/EarthquakeApp/Documentation/Q2_Code.png?raw=true)

### Brief Explanation
1.	Create a new intent with the URL to be viewed based on the button click.
2.	Start the intent.

## TODO 5

### Code
![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_3/EarthquakeApp/Documentation/Q3_Code.png?raw=true)

### Brief Explanation
1.	Added internet permission request.

## Extra

### Code
![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_3/EarthquakeApp/Documentation/Q_Code.png?raw=true)

### Brief Explanation
1.	This code checks the network state for the WiFi or for mobile networks and returns true or false based on it.
2.	If the App gets connected to the internet then it will show a toast with Connected.
3.	Otherwise, it will give a toast saying check network connection

# Output
![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_3/EarthquakeApp/Documentation/Q_Output.jpg?raw=true)
Toast showing no internet.

![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_3/EarthquakeApp/Documentation/Output_1.jpg?raw=true)

List of last 10 Earthquake

![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_3/EarthquakeApp/Documentation/Output_2.jpg?raw=true)

Tapping on any one of them opens the website for that specific Earthquake.


# Conclusion
We learned how to make requests in android studio and parse JSON Data.

## [Youtube Link](https://youtu.be/7p91kJNCnVY)
[Download App](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/raw/master/M2_ICP_3/EarthquakeApp/Documentation/E_Quake.apk)