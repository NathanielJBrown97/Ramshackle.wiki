# Settings Page    
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/62fa1554-0a2b-40ca-a5b2-934d6dc7b711)  
On the settings screen the user is able to flip two switches which will toggle global variables for the users account. Indicating whether or not they prefer to be in light or dark mode, as well as if they wish to receive notifications for upcoming events. This page can be accessed using the nav menu (by clicking the ram at the top left). The user can navigate to another page via the same menu.  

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
  
### Theme Change Block  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/e0f98450-31b2-4f9e-85e0-ddad5c045149)  
Whenever the theme layout Boolean changes; this block checks if the value is true. If so it loads the dark mode settings, otherwise it will load the light mode settings for the app.

