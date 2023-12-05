# Dashboard Page
### Variable Initialization  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/53bd5be6-a755-4cfe-a21b-0dc53b952ae3)  
This page starts by initializing an app variable called screenNav to an empty string. This is updated upon a rooms button press; and determines where the event should be stored in the database. Separating plans for a room by room basis.
### When Dashboard Opens  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/51d2b135-482b-41d7-901f-5a486c9c3d89)  
Upon opening the page, the app will pull the users name from the backend and set the Name label to their name! This is for a customized welcome message.  
### When A Room button is Pressed  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/cd2c77b4-477f-4e77-893b-672a31f51297)  
Upon a button being pressed the program will navigate the user to the planning screen; and set the screenNav variable to the title of the room. (This variable will be used for database storage management).  
### Theme Layout  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/1ec68f95-df39-45e9-8f4b-88c07a239762)  
Upon any changes to the theme layout boolean; the program will check if the value is true and set the theme to dark mode if so. Otherwise; the block will set the theme to light mode.