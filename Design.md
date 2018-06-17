UML Diagrams - <br />
Description:
In the class diagram, there are three domain objects, samples, reports and notifications. A report can have many samples. Samples has attributes, sample type, sample date and sample expiry date. A patient can give many samples which is a 1 to many relationship. The roles in addition to admin and anonymous user are staff and patient. Staff can upload reports and the patient can view them. Once the staff uploads a report for a particular patient, the patient receives a notification. The patient can schedule an appointment using a third party API.
![Staff sequence diagram](https://github.com/ojaspatwardhan/cs5610-project/blob/master/Staff%20Sequence%20Diagram.jpeg)
![Patient staff sequence diagram](https://github.com/ojaspatwardhan/cs5610-project/blob/master/Staff%20Patient%20Sequence%20Diagram.jpeg)
![Patient sequence diagram](https://github.com/ojaspatwardhan/cs5610-project/blob/master/Patient%20Sequence%20Diagram.jpeg)
![Class diagram](https://github.com/ojaspatwardhan/cs5610-project/blob/master/Class%20Diagram%20for%20Pathology%20Lab.jpeg)
![API sequence diagram](https://github.com/ojaspatwardhan/cs5610-project/blob/master/API%20Sequence%20Diagram.jpeg)