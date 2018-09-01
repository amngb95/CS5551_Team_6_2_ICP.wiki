# Team Details 
1.Member name : Anvesh Mandadi

class id : 34

2.Member name : Jaya Prakash Ravella

class id : 42

# Objective
The objective is that we need to create HTML Page having two text buttons(StateId,City) after giving the required input press the show weather button then page will display weather details of given city like Time,Temperature and Weather condition for next 5 hours.

# Input
StateId : CA

City : San Diego

# Output

The below image is initial page of screen

![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP2/Documentation/weatherdetails_initial%20Page.png)

Final output screen Image is below

![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP2/Documentation/Weather_Details.png)

# Code Explanation
First we need to give input values for stateId and city then press get weather button it will call getWeather() function where AJAX call will happened.In Ajax API call we need to pass two parameters dynamically then it will give the Response json of Hourly forecast from that json we need to retrive the Temprature,Time and weather Condition.Finally we need to display these three fields in Tabular format. 

# Conclusion

Finally Html Page is Created for getting Weather details shown in output image.