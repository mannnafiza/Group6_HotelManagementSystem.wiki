## Metrics and Measurements


***


## Use Case Documentation

### Use Case 1: Admin Module

### Use Case 2: Login and Registration Module  
The _login module_ involves taking input from the user and verifying it from the hotel's database.
This use case performs the following tasks:

Prompts the user to fill the login credentials
* Contains a link to reach the registration screen, in case the user is new to hotel's website

* Contacts the Validate class to check if no input field is left blank and password meets its minimum requirements

* Contacts the Authenticate class to verify the entered credentials

* Cancel button to clear all the input fields

* Takes the user to reservation screen upon successful login.

The _registration module_ involves taking input from the user and storing it into the hotel's database upon validation.

This use case performs the following tasks:

* Prompts the user to fill the registration credentials

* Contains a link to reach the home(login) screen, in case the user already has an account

* Contacts the Validate class to check if no input field is left blank and password meets its minimum requirements

* Contacts the Authenticate class to verify the uniqueness of username

* Stores the user's profile into the database

* Cancel button to clear all the input fields

* Takes the user to home(login) screen upon successful login

* The Home(Login) and Registration modules make use of Validate, Authenticate and DBHelper class to perform its operations.

### Use Case 3: Review Module

### Use Case 4: Reservation Module

The Reservation module covers the process of reservation for the available facilities of the hotel.  
This use case fulfils the following requirements of user:
<ul>
<li>selecting a reservation type
<ul>
<li>Restaurant</li>
<li>Rooms</li>
<li>MeetingHall</li>
<li>Banquet</li>
</ul></li>
<li>Select the stay duration
<ul>
<li>Number of Days</li>
<li>Number of Hours</li>
<li>Date</li>
<li>Time</li>
</ul></li>
<li>Choose Meal Inclusive/Exclusive</li>
<li>Choose Meal Type Veg/Non-Veg (in case of a restaurant)</li>
<li>Choose Additional Services</li>
</ul>


This module has basically three kinds of users: customer, front desk (employee) and the administrator.

### Use Case 5: Billing Module

### Use Case 6: Report Module

### Use Case 7: Room Service Module

### Use Case 8: Inventory Module

### Use Case 9: Staff Module
***


## CRC Cards
[_CRC Cards_](https://github.com/mannnafiza/Group6_HotelManagementSystem/wiki/CRC-Cards)

***


## Test Screenshots
### _White Box Test_


[_WhiteBox Tests_](https://github.com/mannnafiza/Group6_HotelManagementSystem/wiki/WhiteBox-Tests)

### _System Test_

[_System Tests_](https://github.com/mannnafiza/Group6_HotelManagementSystem/wiki/System-Tests)

### _Unit and Integration Test_
[_Unit Tests_](https://github.com/mannnafiza/Group6_HotelManagementSystem/wiki/Unit-Tests)

***


## Security Risk Analysis


***


## User Documentation
[_User Documentation_](https://github.com/mannnafiza/Group6_HotelManagementSystem/wiki/User-Documentation)

***


## Bugs