# Setting the role of a user and creating a user -
* Login with admin credentials set during installation.
* On the admin page, go to Create/ Edit user.
* Create a new user with username and password as "alice".
* Optionally you can sign up as a new user with username "alice" and password as "alice123". Note, the password has to be "alice123" or any other string which is at least 8 characters long because of password validation.
* If you create the user from the admin panel, then you have the option of assigning the role there itself.
* Otherwise you will have to manually set the role of alice to "technician" in mongodb.
* Either ways, set the role of alice to "technician".
* If you now log in as alice, you will be directed to the technician page where you will see a list of appointments booked with alice with details of the patients.
* So if you have booked an appointment as a patient the your details will automatically be listed on the technicians page which the technician will see when he/ she logs in.
* Hence, a patient (user) books an appointment with a technician (user).
* The roles have already been set on heroku.