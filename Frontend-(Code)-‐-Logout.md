# Logout Page    
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/1399105a-5c7c-4064-8455-b37fe2761d2f)  
On the logout page the user will be able to press the logout button to log out. The user navigates to this page from the navigation icon (the Ram in the top left) the user can also navigate out of this page the same way.  

### Upon Navigation Logout Click  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/693a6ff5-5b56-47e8-ac3c-98497de06b37)  
When selecting logout via the drawer menu in the ramshackle side-nav bar the program will call logout and initiate the firebase logout.  
 
### Upon Logout Button on Page  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/a3ba8742-1963-438b-b02a-cd9b223541d4)  
When the button to logout on the page itself is pressed; the page will initiate a firebase sign out function, logging the user out. Then it will navigate back to the authentication / log in screen.  
 
### Upon ThemeLayout Change  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/7f483057-a1cd-43d5-b17d-6c697c206bbe)  
Whenever the theme layout Boolean has been changed or toggled, the blocks will do a simple if/else operation to check if the layout is set to true. If so it will set the page to Dark Mode settings, if not it will set the page to light mode settings.
