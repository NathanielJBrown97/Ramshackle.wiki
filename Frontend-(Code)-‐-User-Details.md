# User Details Page  
### Variable Initialization  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/632c81ac-69d9-422a-b52d-4a159f027451)  
This page will initialize a cloud variable to the users profile to store their name. This will be used to identify users, and within a little welcome message on the dashboard.  
### When Button Save Is Pressed  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/c50f1d8f-e8fc-4bc0-a9b5-8412c2bafb55)  
Upon the button being pressed the program will check if the input field for the users name is empty; if so it will display an appropriate error message. Otherwise the program will set the cloud variable in the users ID folder within the database. Afterwards it will navigate to the Dashboard and the user can start using the app!   
### When Nav User Details is Clicked  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/93212c3f-bc40-4e6e-a0aa-476f28ae6b0c)  
Upon clicking the NavUsers detail the program will call the toggle drawer menu for the user details page. 
### Theme Layout Change  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/af249330-fde2-4c61-9c54-c1aa250805cf)  
Upon the layout variable being changed the program will simply check if the value is true; and set the settings to dark mode if so. Otherwise it will set the theme to light mode.