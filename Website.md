The website is an angular/node web application that uses a Google Firebase Realtime database.
<br><br>
# User Authentication
The website has both sign in and sign up options. On sign up the user will be prompted for username and password. The password then has a random salt appended to it and then hashed to securely store information. The usernames, salt, encrypted password, id and email are stored under the therapists branch of the database
<br><br>
# Brief Tutorial
Within the project there currently exists two angular classes: authenticate and contacts. These two classes contain components that have both their own ui and logic.
<br>
## Authenticate
Contains two components: sign-in and sign-out, as well as containing a therapist class and a authenticate service.
<br>
### Sign-In
Contains UI element for the sign-in screen also contains methods to register the data into a therapist object then pass the therapist to the authenticate service.
### Sign-Up
Contains UI element for the sign-up screen. Also contains a query and validate method to check if login credentials are correct. Calls salt and hashing methods from authenticate service for authentication
### authenticate.service.ts
Only has the functional code for the authentication class. This includes salt generation, hashing method, verify password, get therapist list, push new therapist as well as a few more minor functions and variables to toggle UI etc.
### therapist.ts
allows for easy instantiation and manipulation of therapist data type. Fields within therapist contain:
* id: string
* name: string
* email: number
* hash: string
* salt: string
 
## Contacts (name is from previous build and too hard to change)
contacts refers to patient data and contains both the UI and logic behind displaying and manipulating the patient data.
### Android-data
This contains the UI and logic in creating the graphs for the patient data given. The graph are created using the [[Chart.js|https://www.chartjs.org/]] library. 
### Contact-list
Contains the UI elements and logic to iterate through and display all the patients within the database. Contains the methods for selecting a patient as the current patient.
### Contact-detail
Contains the UI content that displays the data within the chosen patient from the Contact-list component
### contact.service
Contains the logic and methods for get, set, edit and delete patient data. The other components call the methods from within this service for executing their tasks.
### contact.ts
allows for easy instantiation and manipulation of contact (patient) data type. Fields within therapist contain:
*  id: string
*  name: string
*  metric1: number
*  metric2: number
*  metric3: number
*  email:string
 
 