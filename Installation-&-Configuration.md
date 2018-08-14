# Creating a local Mongodb database -
Create a local mongodb database called webdev-project using the command "use webdev-project".

# Changing server.js in node-mongodb-user-profile -
* Go to server.js in backend and change the mongoose.connect url to "mongodb://localhost/webdev-project".
* Change the Access-Control-Allow-Origin value to "http://localhost:4200".

# Changing package.json in frontend -
* Change the start command under "scripts" to "ng serve" and remove the heroku-postbuild field.

# Changing system time to IST(UTC +05:30) -
* Change the system time to IST as this is essential to schedule an appointment. This is because of the way the appointment scheduling external API functions.

## On the contact us page, your query will be sent to webdev.summer.project@gmail.com. Similarly the email id you enter in the footer and contact us page to get in touch will also be sent to the above email id.

# External API's used -
* Appointment scheduling - onsched scheduling API.
* Symptom checker - apimed API.

## The below procedure has to be done only once for the initial user you create.
1) Go to home page.
2) Click on Sign Up and create an account with username and password. Note that password must be at least 8 characters in length otherwise an error message will be displayed.
3) There should be collection called user now.
4) Assign the user "role": "admin" using mongodb update statement.
5) This user is now the admin.
6) You can sign in using the username and password to get access to the admin page.
7) Any further users created can be edited from the admin page.

## In case you directly want to create an admin user with username and password as "admin", please follow the steps below -
* Create a collection called user using mongodb syntax.
* Create a user with username, password and role fields as "admin".
* Login with the username and password as "admin" to get access to the admin page. 
* Any further users can be created, updated and edited from the admin page.