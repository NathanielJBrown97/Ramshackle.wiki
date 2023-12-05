# Authentication Screen  
On this screen the user will be prompted for their email and password to sign in to the app, and pull their information from google Firebase. Alternatively, it functions as a sign up page as well if the user presses the button to do so.

First we start by initializing a series of app variables, cloud variables, and stored variables. You can see these below:  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/219b24d7-96ac-480e-a874-66dea0a14cac)  
  
### Booleans  

**ThemeLayout** - is used to toggle a cloud variable between true and false; indicating whether to load the app in Dark Mode theme or Light Mode theme. This will be stored in the database to 'save' the users preferences and load the appropriate setting each time the user launches the Ramshackle app.  

**currentlySigningUp** - is used to toggle an app variable which switches the sign-in or sign-up button's functionality to the alternative. Nothing is stored in the database from this.  

  
### Strings  

**currentProjectNum** - This is a string initialized to null; it is intended to be mutable and used for a dynamic display of a current project. As the user selects a given project; it will set the 'currentXXXXYYYYY' variables accordingly from that folder in the google firebase. This particular variable will identify the number the project is associated with which will help pull the name, details, and date from the correlated project folder in the users profile.  

**currentProjectName** - Linked via the currentProjectNum the current projects Name will be pulled from the associated folder.  

**currentProjectDate** - Similar to above; but for the date the event is planned for.  

**currentProjectDetails** - Similar to above; this pulls from the associated folder identified by the currentProjectNum. This will pull the 'details' which is essentially a user input description of the task that they have planned for a given day.   


### Stored  

**email** - This is stored through google authentication and is displayed by a unique id string of characters in firebase; it is hidden from Ramshackle employee's and we do not have access to this information.  

**password** - Same as above.  
  
  
### When Authentication Screen Loads  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/2cd2205b-2283-4e35-9853-6302dc147cee)  
When the screen loads the page will check if the stored email and password are not null; this would indicate there is a profile for the user at the stored email and password. From here the body of the if/do statement sets the currentlySigningUp app to false (because the user is signing in). Then it will set the email input and password input text to the stored email and password values.
  
### Sign In Button  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/4aabff99-e3d8-4536-9007-803c1c0b2f6f)  

Upon clicking the sign in button; sets the app variable 'currentlySigningUp' to the opposite of the current value.  
  
### When currentlySigningUp Changes  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/afb8c323-5a08-45c9-bd32-863b3ff94c4f)  

Upon initialization or changing; check if the app variable is true or false. If true; toggle the invisible hidden sign up group to true and set the text to Sign Up, with an option to 'sign in instead'. Alternatively; if the currentlySigningUp boolean is false. Then ensure the hidden sign up group is set to false, then set the sign up button to display 'Sign In' and provide the option to toggle to 'sign up instead'.  
  
### If you Press The Sign up Button  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/545bf3c4-8dc0-4b94-808b-65487f65f9f9)  

If the boolean for currentlySigningUp is true; initiate the sign in function, otherwise initiate the sign up function. (Both Explained Below)
  
### Sign In Function
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/57131b62-1a20-49ad-92a4-0110848a060f)  





