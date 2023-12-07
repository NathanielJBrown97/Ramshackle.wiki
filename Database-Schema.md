# Database Schema Breakdown  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/5e70ba24-cb3a-4a20-9a1a-2d04751fb841)  
This is an example of the schema per user within our firebase database. It is worth noting that this schema will repeat 4 times for each of the project specific folders. For the sake of not submitting 500 lines of a schema we have boiled this down into one set and eliminated the repetition. **This still encompasses every aspect of our backend storage, nothing deviates from this schema other than repetition with an additional numerical value at the end; i.e. project1, project2, project3, ect...**  
  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/ec093f75-d4a4-467d-8910-cdbab67c9d26)  
The first object is the main folder (and organizational) layer of the schema. This creates 6 folders (1 for each room type) and two global variables for the given user. The folders will open into a collection of more folders and individual data containing given projects for the unique room. More on this later. The two variables stored for the user are a string for the users name, and a boolean indicating the preference for theme layout chosen by the user in their settings.  
  
![image](https://github.com/NathanielJBrown97/Ramshackle/assets/123994877/e4af0895-db64-4f77-9adf-9e1d6b528474)  
Within each of the unique room folders these objects will be stored within. A Project(1 - repeats through 4, but omitted for clarity of explanation.) folder which contains Project Date, Project Details, Project Invoice, and Project name folder...   
Project Date:  
Contains a string for and a format identifier of date. This is used to store the date the project will be initiated or completed by.  
Project Details:  
This will contain a string which is used to store key information the user wishes to store; i.e. phone number, company name, any key information.  
Project Invoice:  
This will contain a string indicating the URL of an image to load; this will be uploaded by the user and used to store the invoice of the scheduled maintenance.  
Project Name:  
Which will just contain a string indicating the name of the given project. i.e. Window Installation, Counter Crew, Boiler Replacement, Ect...