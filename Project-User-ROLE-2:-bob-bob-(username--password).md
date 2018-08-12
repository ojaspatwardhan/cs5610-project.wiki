# Role 2 (patient) -
* While logged in as bob, you can update details from your profile page and click on make an appointment to schedule an appointment.
* When you update the details, it is important to enter a valid email id as this will be used by the forgot password service.
* While scheduling an appointment, make sure the date is no more than two weeks from the current date.
* The times have been limited from 9 AM to 8:30 PM on weekdays and 9 AM to 8 PM on Saturday because those are the assumed working hours of the lab.
* After selecting the date and time and clicking on the "Book" button, if the selected time is available for the selected date, an alert message will be displayed saying the selected slot is available. The "Confirm" button will then be displayed next to the "Book" button.
* After clicking on the "Confirm" button, it is important to fill in the details properly (with respect to the format of the email) and not just some dummy text.
* After confirming the appointment, the user will be redirected to the profile page where the details of the user and the details of the appointment will be displayed.
* The user can either cancel or reschedule the appointment.
* If the user clicks on the reschedule button a list of available times for the same date will be displayed.
* The user can reschedule by clicking on the book button.
* The appointment details will be updated and the new appointment with updated time will be displayed.
* If the user does not confirm the appointment, then it will not be displayed on his/ her profile page.
* Can also request for email id and password by clicking on forgot password in the login modal.