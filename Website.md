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
 