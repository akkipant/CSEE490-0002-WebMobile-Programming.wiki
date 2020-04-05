# Introduction
In this ICP we learnt how to create a multiple activity app by using many different components like RadioBox and CheckBox.

# Objective
We have to create a pizza customization app that gives user choices and then place the order using E-Mail.

# Approach/ Methodology

### Code
![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_2/Documentation/main_code.png?raw=true?raw=true)
![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_2/Documentation/topping_code.png?raw=true?raw=true)
![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_2/Documentation/order_code.png?raw=true?raw=true)
![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_2/Documentation/main_layout.png?raw=true?raw=true)
![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_2/Documentation/topping_layout.png?raw=true?raw=true)
![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_2/Documentation/order_layout.png?raw=true?raw=true)

### Brief Explanation
1.	First taking the input from all the editText fields and passing them to intent to parse velues
2.	In the next activity I used multiple RadioButton with RadioButton Groups to get only single entry in multiple options. Also used checkboxes to get a multiple selection for meat and veggies.
3.	Used getCheckedRadioButtonId() to get the selected RadioButton.
4.	Used isChecked() to check if the checkBox is checked.
5.	Then Based on all the options proceeded further to calculate price and call the orderSummary intent.
6.	Then in the next intent I created all the summary String that needs to be printed and emailed.
7.	I used email intent to call the email app where I set who to set the Email, Subject line and the Body.

### Output
![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_2/Documentation/home.jpg?raw=true)
![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_2/Documentation/toppings.jpg?raw=true)
![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_2/Documentation/summary.jpg?raw=true)
![](https://github.com/akkipant/CSEE490-0002-WebMobile-Programming/blob/master/M2_ICP_2/Documentation/mail.jpg?raw=true)

# Conclusion
We found how to work with the different components and their in-built functions to get the best User Experience for the user.

## [Youtube Link](https://youtu.be/dwRIkMUnhp0)