# Planning Screen Page    
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/e910a8c0-58a4-4d44-aa0b-fd8062281e4c)  
On the planning screen; the user will have navigated here upon choosing a room to modify. Each of the created new projects (or pulled existing projects) will be loaded to/from the google firebase under a folder for the specified room. The user will be able to plan a new project and establish a 'date' and 'name' of their project they wish to plan. They will then have the option to expand upon this project by selecting 'view' which will navigate them to the 'project details' page in which they can upload an invoice image and write a more in depth description or specifics to the planned repair.  

### Upon Planning Screen Opening  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/c29b36c7-aff6-47ff-b124-95291e1b87cf)  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/a27c2be3-a020-4873-b442-5f3bb176e1ec)  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/182c0a82-2db9-41bb-b49a-68ebeb78aeea)  
  
When the planning screen first opens the first thing this block does is set the header text to the app variable screenNav variable (i.e. which room you are currently editing), followed by a new line and Let's Plan text. This is the header you will see at the top of the page indicating you're currently planning and what for which room.  
Next a large if/do/else will run; with a series of nested if/do/else inside of it. The purpose of this is to contort the display of the planning page dynamically so that one page can be used to plan every room. Rather than having 8 extremely similar pages of code repeat themselves. Within the first if/else; the block will check if the cloud variable for the user ID is currently null. If this is the case then it will set the cloud variable for the user ID to an object with a null name and image. This essentially keeps the app from freezing if the user decided to skip the User Details input at the start. Otherwise; (and more often) the current user will have a set userid. In these scenarios we will now run a series of if/do/else statements in succession for each of the 4 project fields available to users.  
The first check:  
If the cloud variable for the current user, for project 1 is not null. The program will pull the data stored in google firebase for project 1. It will then check if the Project date is not an empty string; if so it will set the visibility of the add, edit, and view buttons to true (visible) and the save buttons to false.
The second check:  
This will repeat the exact same process as above for the 3 remaining projects. There are 3 if/do/else blocks per project. One handling the Project Name data validation and another handling the project date data validation, and a third handling the details project.     
  
### Upon Project Save  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/48a9f97a-cb64-415b-871a-091d4cbd8e3e)  
There are 4 of these; 1 for each project. A good point of improvement in the future would be to turn these into a save function as opposed to rewriting the same code 4 times.  
When the save is initiated if/do/else statements will run. The first will check if the project Date input window is empty; if so the phone will vibrate and display to the error label that the date cannot be left blank. Otherwise; the date was input correctly and the block will set the cloud variable for the user id of the given project number's project date variable to the text within the project date input box's text. Then a very similar if/do/else will be ran; but for the project's name variable instead of the date.  
Finally the block will check if the input for the date or the name were empty. If either is true it will ensure the input boxes are still visible; otherwise the user updated BOTH values correctly and it will toggle the visibility of these input boxes to false and then set the labels themselves to true.  
  
### Upon View Button Click  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/f6a83441-7862-44d5-9954-6c29665d03b0)  
When the view button is pressed; it will initialize the app variable for the currentProjectNum and Name to the current project number. Similar to the previous 'save' buttons functionality, this could be reduced into a function to reduce the amount of repetitive code.  After setting the variables the program will navigate to the project Details page where the user can then edit the specifics about their plans.    
  
### Visibility Toggles for Add / Edit Buttons  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/991e9421-20e2-4b63-aeef-3085d29300e9)  
Whenever the add button is changed it will toggle the visibility of the add button to false, and the current project group (1-4) and the date input box to visible. When the edit button is pressed the same functionality will occur; the input boxes for name, date will switch to true, the buttons for save will toggle to true, and the button for view will be set to false.   
  
### Theme Layout Change  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/f7e7d81c-c4fd-4e81-849e-f521a7ee0d06)  
Simple check if the cloud variable is equal to true; if so it loads the dark mode settings. Otherwise it will load the light mode settings. This will happen one time; if and only if the theme layout has been changed or initialized recently.
