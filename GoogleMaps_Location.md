# Team Details

1.Member name : Anvesh Mandadi
* class Id : 34

2.Member name : Jaya Prakash Ravella
* class Id : 42

# Objective
The main purpose of the application is to display the users current address with latitude and longitude in android location using the Google API

# Code Explantion
First we need to create the Google API key to use in the application.The following screenshot is below 
![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP5/Documents/Google%20Api%20Key.PNG)

After creating the API Key we need to modify the API keys in AndroidManifest.xml, gradle.properties, strings.xml and also add the necessary permissions in the android manifest file in CameraApplication Project.

![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP5/Documents/Android_Manifest.PNG)

![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP5/Documents/Maps_Api.PNG)

![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP5/Documents/gradleproperties.PNG)
To get the Latitude and longtitude of current location we used Geocoder module .Check the necessary permissions whether the permissions has been granted or not and request for latitude and longitude of the current location.The following screenshot explains the same.
![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP5/Documents/LatLong.PNG)

After getting the latitude and longitude values pass those values to a function and add a marker to that particular location with latitude and longitude values.The following Screenshot is below 
![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP5/Documents/MarkerPosition.PNG)

# Output Screen
After running app the initial screen is displayed as below
![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP5/Documents/Initial_Screen.png)
In the above screen click the Display location button then it will shows the user current address as below 
![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP5/Documents/Output_LatLongitude.png)

# Conclusion
Finally the users current location is displayed with latitude and longitude in Google maps using Android Application.

Find the ICP partner Jaya Prakash(class id : 42) git hub link in the below section
https://github.com/PrakashRavella/CS5551_Team_06_ICP/wiki/ICP5