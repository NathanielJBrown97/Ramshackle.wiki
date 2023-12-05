# Settings Page  
### When Settings Page Opens  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/4197ff17-5faa-4ac3-a572-d6f30d72d574)  
Upon the page opening the app runs a check to determine the value of the ThemeLayout boolean, specifically if it is set to false (i.e. the user prefers light mode) if this is the case it switches the value of the toggle to false (as it naturally defaults to true).  
  
### When Nav Bar is Pressed  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/945a16e3-b791-4c9b-810b-fe86b48d8ede)  
Upon the navigation bar it calls the settings toggle drawer menu; which is our side bar navigation menu.
  
### When Dark / Light Toggle is Flipped  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/311911d0-51c2-4d9e-bba7-7750ec393381)  
Whenever the dark/light theme toggle is flipped, we run an if do else check. If the value is new; it will set the label to the switch to dark mode and set the ThemeLayout boolean to true for dark mode enabled. Otherwise it will set the text to 'Light Mode' descriptor and set the cloud variable to false, for light mode enabled. 
  
### On Notification Toggle Switch  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/0f21adb3-69ab-4c21-ba2c-cdffc22f1926)  
Upon the switch being enabled the label text either switches to notifications enabled or notifications disabled. This feature was not fully implemented as it was one of our later, and less important User Stories. The framework for implementation is on the page.
  

