# Project Details Page  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/ff688a3a-96e9-41af-96db-c6fdeb44f24a)  
On the project details page; the user will have already selected a room via the dashboard, and selected an individual project via the planning screen. After selecting to view the project they will be brought to this screen where they can update extensive details on the project; perhaps the company name, a phone number, ect. As well the user can upload an image of their invoice for the service.  

### When The Page Opens    
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/2ed092ee-e29a-4e23-87c8-581d1d007db4)  
Two primary if/else checks will happen. First the block will check if the cloud variable for the project's **invoice** is  within their profiles database storage. If these values return null; the page will set the imgInvoice visibility settings to false. Otherwise; something exists and the imgInvoice will pull the cloud variables storing the invoice itself.   
Next the block will run the second if/else statement and look to see if the project's **details**. If the data returns null; it will set the details text to an empty string. Otherwise, there is data to pull and it will set the label to the text stored in the details storage variable in the database.  
Finally the program will simply set the Project name and date to the app variables stored via the currentProjectName/Date. (Initialized in the authentication screen)  
### Upon Button Click for Add Image  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/aa54d24c-30a3-45b6-ac5a-c973a80b974c)  
This will simply toggle the show invoice group function.  
### Cancel or Save Button  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/e6ab39d7-1ebb-4f1f-aed6-2bed4f1551b6)  
Upon pressing the cancel button; the block will toggle the img invoice visibility to false, then hide the invoice group. Save image will simply hide the invoice group.

### Return Button  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/6390b0f2-a343-4a09-af2f-3a1802a158cb)  
When you click the return button, the block will navigate back to the planning screen.  
### When Nav Details is Pressed  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/1947bd9a-bcdb-4bed-a48c-addf1a9e17eb)  
When clicking the nav details button, the block will call the project details drawer menu toggle. Allowing navigation to and from the site.    
  
### Edit Details Button Press  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/cd2f29f8-2c1c-4ed0-86c5-5b9d3cf8d0d0)  
When the user clicks the edit details button; an if statement will check if the detail text has content currently (i.e. if the value is not null). If so it will edit the text in the label to the input boxes text. Then it will set the input details and save details to visible, and toggle the project details and edit buttons to invisible.  
  
### Save Button Details Press  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/6e26d9eb-3dfe-4a0f-9137-71df60b14d96)  
Upon the save details button press this block will toggle the project details and save details input / button invisible; and toggle the visibility of the hidden project details text and edit button/labels to visible. Then set the text of the hidden details to the input project details text. Finally the block sets the cloud variable under the current project, and project details to the text within the input project details box inside the google firebase.  
  
### Show / Hide Invoice Group functions  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/13a1fbd9-5fee-4dc0-ba95-d55f8f5064c6)  
Both of these functions check if the group invoice photo is visible or false. If the show invoice function is called and the group invoice photo group is not visible; it will toggle them on an remove the add image button. Similarly if the hide invoice function is called and the invoice photo is currently visible; then it will set the invoice photo to false and toggle the button to visible.  