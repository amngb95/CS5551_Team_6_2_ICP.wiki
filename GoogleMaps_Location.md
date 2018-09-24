# Team Details

1.Member name : Anvesh Mandadi
* class Id : 34

2.Member name : Jaya Prakash Ravella
* class Id : 42

# Objective
The main purpose of the application is to display the users current address with latitude and longitude in android location using the Google API

# Code Explantion
First we need to create the Google API key to use in the application.The following screenshot is below 

After creating the API Key we need to modify the API keys in AndroidManifest.xml, gradle.properties, google_maps_api.xml and also add the necessary permissions in the android manifest file in CameraApplication Project.


To get the Latitude and longtitude of current location we used Geocoder module .Check the necessary permissions whether the permissions has been granted or not and request for latitude and longitude of the current location.The following screenshot explains the same.


After getting the latitude and longitude values pass those values to a function and add a marker to that particular location with latitude and longitude values.The following Screenshot is below 



# Conclusion
Finally the users current location is displayed with latitude and longitude in Google maps using Android Application.