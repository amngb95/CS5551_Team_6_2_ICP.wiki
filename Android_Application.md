# Team Details
1.Member name : Anvesh Mandadi

class id : 34

2.Member name : Jaya Prakash Ravella

class id : 42

# Objective
Create an Android Application with Translate activity having two language dropdowns so that the user will be able to select any available languages from source and the target language to be translated to and then Logout button is to be added to translate page to take back the user to login page.

# Input and Output
![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP4/Documents/Tranlate_Activity_1.png)
![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP4/Documents/Translate_Activity_2.png)
![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP4/Documents/Tranlate_Activity_3.png)
![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP4/Documents/Tranlate_Activity_4.png)
![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP4/Documents/Tranlate_Activity_5.png)
## Error Scenario
![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP4/Documents/Translate_ErrorScenario.png)

# Code Explanation

 Change of credentials, The Thing I did is changing the validation logic, In LoginActivity.java --> checkCredentials() method rewrote the condition to other credentials.
![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP4/Documents/LoginPage.PNG)

Adding multiple language selection, In content_translate.xml file drag and dropped the two spinner containers one to select source and one to destination language. Added unique ID's to each of them as spinnerSrc and spinnerDest. 
![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP4/Documents/View.PNG)

In TranslateActivity.java file, declared dropdownSource, dropdownDestination Spinner objects to access two inputs respectively. In onCreate function the array of available languages are set to this 2 spinners. 
![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP4/Documents/Dropdown_part.PNG)

In TranslateActivity.java file -> translateText() method, added the logic to handle this inputs and concatenated the selected inputs along with text to translate to the url. 
![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP4/Documents/TranslateText.PNG)

For LogOut Part we need to create the LogOut button.when the logout button clicked the logout() function will be called to take back the user to login page.
![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP4/Documents/LogOut_Button.PNG)
![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP4/Documents/LogoutFunction.PNG)

# Conclusion
Finally,Android App is developed to Translate the text from source to Destination Language and also learn how to run the Application on Device.

# References
https://developer.android.com/training/basics/firstapp/creating-project

# Bonus
Differentiating the Linear, Framed, Relative & Constrained layouts.

Android LinearLayout is a view group that aligns all children in either vertically or horizontally.
In Frame Layout is designed to block out an area on the screen to display a single item. Generally, FrameLayout should be used to hold a single child view, because it can be difficult to organize child views in a way that's scalable to different screen sizes without the children overlapping each other.
RelativeLayout is a view group that displays child views in relative positions. The position of each view can be specified as relative to sibling elements or in positions relative to the parent RelativeLayout area to the bottom, left or center.
A ConstraintLayout is a ViewGroup which allows you to position and size widgets in a flexible way.

Differentiating implicit and explicit intent.

An application can define the target component directly in the intent known as explicit intent and implicit intent ask the Android system to evaluate registered components based on the intent data

Do the android apps have main() –Justify your answer in either case.
There is no need of main() for android apps, In the case of Android, the Dalvik Virtual Machine is designed to find a class which is a subclass of Activity and which is set as a LAUNCHER to start the execution of the application from its onCreate() method, so there is no need of a main() method.
