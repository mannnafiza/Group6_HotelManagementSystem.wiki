## Metrics and Measurements

| Metric | Count or Value|
|--------|:---------------:|
|1. No. of Errors Uncovered|6|
|2. Defect Removed|5|
|3. Defect Removal Efficiency(Probably)|0.5|
|4. Reusable Components(classes)|3|
| 5. Resources Measure (people/tools)| 3/5 |
|6. Scheduled vs Actual Milestone dates|on time|
|7. Number of use cases implemented|9|
|8. Number of support classes|3|


***


## Use Case Documentation



[_Use Cases_](https://github.com/mannnafiza/Group6_HotelManagementSystem/wiki/Use-Cases)

### Use Case 1: Admin Module


**Primary Actor**: Admin

**Goal in context**: To manages all the operations in the hotel.

**Preconditions**: System has been programmed to valid username and password credentials.

**Trigger**: The admin makes reservations, manages staff and inventory.


**Scenario**: Admin can perform the following operations


* Make reservations.

* Add new Inventory.

* Place New Orders.

* Update the Inventory.

* Add new staff member(s).

* Delete current staff member(s).

* Update the data of staff member(s).

* List all staff members.

<ul><li> Generate Reports for:
<ul><li>Reservations</li>
<li>Transactions</li>
<li>Inventory</li>
<li>Reviews</li>
</ul></li></ul>

**Exceptions**: 
* Password Reset can be done by Admin.

* If admin credentials are not secure, whole system can be compromised.

### Use Case 2: Login and Registration Module  

**Primary Actor**: Guest or User

**Goal in context**: To enter the portal of the hotel.

**Preconditions**: System has been programmed to valid username and password credentials.

**Trigger**: The user enters the home page by login successfully.


**Scenario**: The _login module_ involves taking input from the user and verifying it from the hotel's database.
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


**Exceptions**: 
* No forgot password scenario implemented.


### Use Case 3: Review Module

**Primary Actor**: Guest or User

**Goal in context**: To provide reviews for the hotel.

**Preconditions**: System has been programmed to valid username and password credentials.

**Trigger**: The user clicks the give review button on home screen.


**Scenario**: This module is responsible for storing the reviews of guests in a text file.

* Guests can simply login into their account and give reviews.

* Guests can see the reviews for hotel as well.

* Admin can generate a report of reviews.

**Exceptions**:
* No Review Filter.

* Other user's reviews can have impact on current user's review.

### Use Case 4: Reservation Module

**Primary Actor**: Guest or User

**Goal in context**: To make reservations in the hotel.

**Preconditions**: System has been programmed to valid username and password credentials.

**Trigger**: The user clicks the specific logo for reservation type on home screen.


**Scenario**: The Reservation module covers the process of reservation for the available facilities of the hotel.  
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
<li>Checking Availability for choosen date</li>
</ul>


This module has basically three kinds of users: customer, front desk (employee) and the administrator.

**Exceptions**:

* User can make multiple reservations for same room on different date (even though stay duration may conflict).


### Use Case 5: Billing Module


**Primary Actor**: Guest or User

**Goal in context**: To pay the bill for reservations in the hotel.

**Preconditions**: System has been programmed to valid username and password credentials and user must have a reservation.

**Trigger**: The user clicks the calculate bill on reservation screen.


**Scenario**: The billing system keeps track of all the reservation related expenditures and prompts the user to pay the total amount.
This module handles the following operations:

* Displays the bill to the customer with reservation details.

* Store the bill amounts and related details of each user into the database.

* Displays the payment screen that enables the user to enter card details for making online payments.

* Perform validations on the card details entered by the user.

* Store the transaction details into the database.

* Displays the receipt to the user after the payment is made successfully.

**Exceptions**:
* If user does not pay the bill, there is not any necessary action for reserved data.



### Use Case 6: Report Module

**Primary Actor**: Admin

**Goal in context**: To generate the report of various activities in the hotel.

**Preconditions**: System has been programmed to valid username and password credentials.

**Trigger**: The admin choose specific option to generate report and click Generate Report button on Home screen.


**Scenario**: This report is responsible for generating reports for different activities in the hotel.
Reports can be generated for:

* all the transactions 

* all the inventory data

* all the reservation data

* all the billing data

* all the reviews provided by guests

**Exceptions**:
* No data security.

### Use Case 7: Room Service Module

**Primary Actor**: Guest or User

**Goal in context**: To add some additional service along with reservation in the hotel.

**Preconditions**: System has been programmed to valid username and password credentials and user must have a reservation.

**Trigger**: The user checks the additional service checkbox on reservation screen.


**Scenario**: The Room Service Module covers the process of the available room service facilities at the hotel.
This use case fulfils the following requirements of the user:

<ul>
<li>user information
<ul><li>user name</li></ul>
</li>
<li>Choose Service type
<ul><li>Choose Meal</li><li>Housekeeping</li></ul>
</li>
<li>When service requires
<ul><li>Time (Minutes)</li></ul>
</li>
</ul>

This module has basically two kinds of users: customer, front desk.

**Exceptions**:
* if user cancels, not a proper management of room service data.

### Use Case 8: Inventory Module

**Primary Actor**: Admin

**Goal in context**: To manage inventory in the hotel.

**Preconditions**: System has been programmed to valid username and password credentials.

**Trigger**: The admin can click on the inventory logo on home screen.


**Scenario**: The Manage Inventory module covers the process of reservation for the available facilities of the hotel.
This use case fulfils the following requirements of user:

* selecting a reservation type List of Inventory Add Property Inventory Change Inventory New Order

* Add Property Inventory Item name Type Number of quantity Total price of Item Category Unit Price

* Change Inventory Edit Inventory Delete Inventory

* New Order Item Unit Price Quantity Amount

This module has basically three kinds of users: front desk (employee) and the administrator.

**Exceptions**:
* New orders are not considered to be in property inventory for future.

### Use Case 9: Staff Module

**Primary Actor**: Admin

**Goal in context**: To manage staff in the hotel.

**Preconditions**: System has been programmed to valid username and password credentials.

**Trigger**: The admin can click on the staff logo on home screen.


**Scenario**: The staff system manages the data for current staff members.

Admin can perform the following operations:

* Add new staff member(s).

* Delete current staff member(s).

* Update the data of staff member(s).

* List all staff members.

Along with adding a new staff member, it enter the data as new user as well.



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
[_Unit Tests_](https://github.com/mannnafiza/Group6_HotelManagementSystem/wiki/Unit-and-Integration-Tests)

***


## Security Risk Analysis

_Likelihood Scale: 1 (less likely) ---- 5 (high likely)_

_Severity Scale: 1(less severe) ----- 5 (very severe)_

|Assets|Identify Threats|document|Likelihood|Severity|
|------|----------------|--------|-----------|-------|
|1. User Passwords stored in database.<br/> Admin has full access.|Decryption Algorithm used in Home Class might<br/> makes the system compromise.|The method containing Decryption Algorithm should<br/> be accessed by any user, not even admin | 1|5|
|2. User's card details used for payment stored in database.|Admin has access to all the user's billing data and to reservation module.|These details must be encrypted| 3|5|
|3. Report Generation can badly violate the privacy of the hotel and the users.|Admin can generate reports for all the transactions and reservation.|These reports should saved in safe environment and must not be edited.|2|4|
|4. Password resetting is done by admin.|The admin resets, and has access to new password as well.|The forgot password technique must be implemented.|3|2|

***


## User Documentation
[_User Documentation_](https://github.com/mannnafiza/Group6_HotelManagementSystem/wiki/User-Documentation)

***


## Bugs


| Bug       | Status         
| ------------- |:-------------:| 
| 1. Proceed Button for Additional Service is inserting the data without reservation confirmation.| Resolved|
| 2. StaffDAO is not creating data for new user.     | Resolved      | 
| 3. RoomService still accepts null values | Pending     | 
| 4. Password gets stored in database as plain text.| Resolved|
| 5. Availability check for reservation is not working according to stay duration| Pending| 
| 6. StaffDAO, radio listener is not working properly.| Resolved|
| 7. Staff Discount is not applied on total bill amount.| Resolved| 
| 8. RoomService, does not set the correct value for meal type.| Resolved|
| 9. If user does not pay the bill, there is not any necessary action for reserved data.|Pending|
