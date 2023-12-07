# Planning Screen Page  
### Upon Planning Screen Opening  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/c29b36c7-aff6-47ff-b124-95291e1b87cf)  
When the planning screen first opens the first thing this block does is set the header text to the app variable screenNav variable (i.e. which room you are currently editing), followed by a new line and Let's Plan text. This is the header you will see at the top of the page indicating you're currently planning and what for which room.  
Next a large if/do/else will run; with a series of nested if/do/else inside of it. The purpose of this is to contort the display of the planning page dynamically so that one page can be used to plan every room. Rather than having 8 extremely similar pages of code repeat themselves. Within the first if/else; the block will check if the cloud variable for the user ID is currently null. If this is the case then it will set the cloud variable for the user ID to an object with a null name and image. This essentially keeps the app from freezing if the user decided to skip the User Details input at the start. Otherwise; (and more often) the current user will have a set userid. In these scenarios we will now run a series of if/do/else statements in succession for each of the 4 project fields available to users.  
The first check:  
If the cloud variable for the current user, for project 1 is not null. The program will pull the data stored in google firebase for project 1. It will then check if the Project date is not an empty string; if so it will set the visibility of the add, edit, and view buttons to true (visible) and the save buttons to false.
The second check:  
This will repeat the exact same process as above for the 3 remaining projects. There are 3 if/do/else blocks per project. One handling the Project Name data validation and another handling the project date data validation, and a third handling the details project.   
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/a27c2be3-a020-4873-b442-5f3bb176e1ec)  
  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/182c0a82-2db9-41bb-b49a-68ebeb78aeea)  
