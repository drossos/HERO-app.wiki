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
