# Introduction
In this ICP we learnt how to create a basic login page using textfields and buttons.



# Objective
Here are the list of Requirements:
1.	The main activity should look as below (make suitable changes for the login app!).
2.	Create the 'LOGIN' button in the login screen.
3.	When clicked on 'LOGIN' button, the screen should navigate to welcome screen if the login credentials are valid otherwise app should display an appropriate message to the user
4.	Create the 'LOGOUT' button in the welcome screen
5.	When clicked on 'LOGOUT' button, the screen should navigate to login screen 

# Approach/ Methodology

### Code
![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_2/Documentation/main_code.png?raw=true?raw=true)
![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_2/Documentation/home_code.png?raw=true?raw=true)
![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_2/Documentation/mainLayout_xml.png?raw=true?raw=true)
![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_2/Documentation/homeLayout_xml.png?raw=true?raw=true)

### Brief Explanation
1.	So I created a empty activity and then added another activity and named it homeActivity.
2.	Using the XML file I set the layout of the app how the UI will look to the User.
3.	Then in MainActivity.java file I created all the variables and created a button listener which gets the data entered in the text fields and starts validation on them.
4.	Once the data is validated the function calls the intent to start another activity homeActivity.java.
5.	Once Logout button is pressed finish() function is called which closes the opened activity.

### Output
![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_2/Documentation/error_output.png?raw=true)
![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_2/Documentation/main_output.png?raw=true)
![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_2/Documentation/home_out.png?raw=true)

# Conclusion
We found how to work with the layout of activity and interface between all the elements in the application.

## [Youtube Link](https://youtu.be/G7cXc-JIQJc)