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

 In LoginActivity.java for checkCredentials() method code has been rewritten to change the Username and Password
![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP4/Documents/LoginPage.PNG)

In content_translate.xml file we need to create two spinner containers one for source and another for destination language. Added unique ID's to each of them as spinnerSource and spinnerDestination. 
![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP4/Documents/View.PNG)

In TranslateActivity.java file, declared dropdownInput, dropdownOutput Spinner objects to access two inputs respectively. In onCreate function the array of available languages are set to this 2 spinners. 
![](https://github.com/amngb95/CS5551_Team_6_2_ICP/blob/master/ICP4/Documents/Dropdown_part.PNG)

In TranslateActivity.java file -> translateText() method, The logic has been added to handle the inputs and concatenated the selected inputs along with text to translate to the url. 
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

LinearLayout is a Layout in which elements will be organised in Horizantal or Vertical view.
Framed Layout is designed to block the particular area on Screen.This layout is used to hold the child view because it is difficult to view different screens with out overlapping.
Relative layout is used to view the child views in Relative Positions and also flexible.
Constrained layouts, it is similar to a Relative Layout in that it uses relations to position and size widgets, but has additional flexibility and is easier to use in the Layout Editor.

Differentiating implicit and explicit intent.

Explicit intents are used to call application activity whereas implicit intents are used to call system level activity to choose the target.

Do the android apps have main() –Justify your answer in either case.

There is no need of main() for android apps, In the case of Android, the Dalvik Virtual Machine is designed to find a class which is a subclass of Activity and which is set as a LAUNCHER to start the execution of the application from its onCreate() method, so there is no need of a main() method.
