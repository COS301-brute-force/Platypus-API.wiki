Our system does not have persistent login data. The 1st time the app is opened, the user is prompted to choose a nickname. The user data is only stored in the server when a user joins or creates a session.  
***
### Create Session
Once the create session option is chosen, a session ID is generated on the server. A new, empty Bill object is also created. The bill is added to the database with the session ID. The user is then added to the session. The user is then prompted to take a picture of the bill. This image is then uploaded to the API. The API then sends the image to the OCR component which processes the image and returns JSON object to the API for storage in the database.  

### Join Session
Once the join session option is chosen, the user is prompted for a session code. The session code is entered and the existing session is then searched for in the database. The user is then added to the already existing session.  

### General Flow
The API will now be responsible for the live communication of item changes between each device. As an item is either created, edited or claimed, the device performing the action emits the action to the API, which in turn emits the update to all connected devices.  
The app also shows the user the total for the items they have claimed, plus a percentage of their total for tip.
  
Once a user selects the option to leave a session, the API is updated and removes the user from the session in the database. Once all users have left, the session is terminated. There is no persistent data storage for a session that has been concluded.