# Authentication Screen  
On this screen the user will be prompted for their email and password to sign in to the app, and pull their information from google Firebase. Alternatively, it functions as a sign up page as well if the user presses the button to do so.

First we start by initializing a series of app variables, cloud variables, and stored variables. You can see these below:  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/219b24d7-96ac-480e-a874-66dea0a14cac)  
  
#### Booleans  

**ThemeLayout** - is used to toggle a cloud variable between true and false; indicating whether to load the app in Dark Mode theme or Light Mode theme. This will be stored in the database to 'save' the users preferences and load the appropriate setting each time the user launches the Ramshackle app.  

**currentlySigningUp** - is used to toggle an app variable which switches the sign-in or sign-up button's functionality to the alternative. Nothing is stored in the database from this.  

  
#### Strings  

**currentProjectNum** - This is a string initialized to null; it is intended to be mutable and used for a dynamic display of a current project. As the user selects a given project; it will set the 'currentXXXXYYYYY' variables accordingly from that folder in the google firebase. This particular variable will identify the number the project is associated with which will help pull the name, details, and date from the correlated project folder in the users profile.  

**currentProjectName** - Linked via the currentProjectNum the current projects Name will be pulled from the associated folder.  

**currentProjectDate** - Similar to above; but for the date the event is planned for.  

**currentProjectDetails** - Similar to above; this pulls from the associated folder identified by the currentProjectNum. This will pull the 'details' which is essentially a user input description of the task that they have planned for a given day.   


####Stored  

**email** - This is stored through google authentication and is displayed by a unique id string of characters in firebase; it is hidden from Ramshackle employee's and we do not have access to this information.  

**password** - Same as above.  

