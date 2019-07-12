# Iteration 2

## State Machine Diagrams

For State Diagrams, Click the link below:

[[State Diagram|State Diagrams]]




***


## Sequence Diagrams

**Home(Login) Module**
![Sequencediagramhome](https://user-images.githubusercontent.com/50970066/61112740-6f617c00-a441-11e9-93c7-3ff8104f289f.png)

**Registration Module**
![Sequencediagramregistration](https://user-images.githubusercontent.com/50970066/61112762-7ab4a780-a441-11e9-87a2-8bec1f9d3fa5.png)

**Reservation Module**

![Sequencediagram1](https://user-images.githubusercontent.com/50968138/61087663-2088f780-a3eb-11e9-8bc5-257c02f61174.png)




**Admin Login**

![Sequencediagram2](https://user-images.githubusercontent.com/50968138/61088246-c38e4100-a3ec-11e9-9597-413be88fb42d.png)




**Staff Module**


![Sequencediagram3](https://user-images.githubusercontent.com/50968138/61089100-efaac180-a3ee-11e9-8abd-a48d43d3482a.png)

**Room Service**
![_1](https://user-images.githubusercontent.com/50972639/61110932-3b845780-a43d-11e9-92d8-303306db9dcb.png)

**Billing Module**
![Sequencediagrambilling](https://user-images.githubusercontent.com/50970066/61112770-7ee0c500-a441-11e9-92a8-be6e7b2e0065.png)

**Payment Module**
![Sequencediagrampayment](https://user-images.githubusercontent.com/50970066/61112779-830ce280-a441-11e9-9ffe-82284f1be549.png)

**Inventory**

![_2](https://user-images.githubusercontent.com/50972639/61111189-ded56c80-a43d-11e9-8041-1c8c5a3f1266.png)

***

## Risk Register

| S.No |    Risk    |   Probability   |   Impact   |   Mitigate   |   Monitored   |   Assigned To   |   Monitoring   |
|:---: |----------|:---:|------------|--------------|---------------|:---:|----------------|
|  1   | Wamp Server goes down| 1     |no database connectivity| some alternative |      July 8, 2019         |  team           |    July 11, 2019            |
|  2   | Privacy Concerns |  2        | information leakage |  change password form in database   |    July 9, 2019           |  kulbir               |       July 11, 2019         |
|  3   | System Configuration Varies|3| System execution problem  |    proper manual for implementation           |   July 8, 2019              |      aman          | July 11, 2019|
|  4   | Implementation of all use cases|1| Loose Marks | Task Scheduling|July 10, 2019| Nafiza     |   July 11, 2019|


***


## Blackbox Testing


| S.No |   Test<br>Name   |    Test Description   |   Expected Output   |   Verified By   |   Date/Time  |   Pass/Fail   |
|------	|--------------------------	|----------------------------------------------------------------------------------------------------------	|-----------------------------------------------------------------	|-------------	|----------------------	|-----------	|
|  1   | Home<br>(Login)|Tests if all the fields have been accurately filled by the user. This test includes the following sub tests<br><br> <ol><li>Test if any of the fields has been left empty</li><li> Matches the user inputs with the information stored in the database</li></ol>|<ol><li>Displays error message if any of the input fields is left blank</li><li>Display the error message if inputs didnot match the ones stored in user_info table</li><li>Keeps prompting the user to re-enter the inputs, untill login is successful</li></ol>|kulbir Kaur| July 11, 2019/ 21:40 | <ol><li>Pass</li><li>Pass</li><li>Pass</li></ol>|
|  2   | Registration|Tests for uniquenes of the username and if all the fields have been filled by the user. This test includes the following sub tests<br><br> <ol><li>Test if any of the fields has been left empty</li><li> Verifies if the same username entry already exists in the database</li><li> Stores the new user entry in user_info table</li></ol>|<ol><li>Displays error message if any of the input fields is left blank</li><li>Display the error message if the same username has been used by some other user</li><li> Displays the error if addition to the table was not successful</li><li>Keeps prompting the user to re-enter the inputs, untill registration is successful</li></ol>|kulbir Kaur| July 11, 2019/ 22:24 | <ol><li>Pass</li><li>Pass</li><li>Pass</li></ol>|
|  3   | Room<br>Reservation|Tests if all the fields are selected, when selecting confirm. This test includes the following sub tests<br><br> <ol><li>Test if all fields are selected</li><li> Checks the availability for room</li><li>Checks the availability for room for stay duration of booked room</li></ol>|<ol><li>Shows the message to enter room type, date, stay duration, meal</li><li>Display the message if room is occupied for same date</li><li>Display the message to the user if room is occupied for same date</li></ol>|Nafiza Mann| July 11, 2019/ 12:49 | <ol><li>Pass</li><li>Pass</li><li>Fail</li></ol>|
|  4   |Banquet<br>Reservation|<ol><li>Check Availability for banquet for date selected</li><li>Test if all the fields are selected</li></ol>|<ol><li>Display the message for already reserved</li><li>Display the message to enter the empty field(s)</li></ol>|Nafiza Mann | July 11, 2019/ 12:57 |Pass|
|  5   |Meeting<br>Reservation|<ol><li>Check Availability for meeting hall for date selected</li><li>Test if all the fields are selected</li></ol>|<ol><li>Display the message for already reserved</li><li>Display the message to enter the empty field(s</li></ol>|Nafiza Mann|July 11, 2019/ 13:05 |Pass|
|  6   |Restaurant<br>Reservation|Test if all the fields are selected|Display the message to enter the empty field(s)|Nafiza Mann|July 11, 2019/ 13:15|Pass|
|  7   |Bill<br>Calculator|<ol><li>Tests if data is being fetched successfully from reservation_info and roomservice_info table</li><li>Tests if classfields of BillingData class are being set accurately as per the fetched tables' data</li></ol>|<ol><li>All the required BillingData class fields are set accordingly</li><li>Display error messages if data could not be fetched from the database</li></ol>|Kulbir<br>kaur| July 11, 2019/ 22:33|<ol><li>Pass</li><li>Pass</li>|
|  8   |Customer<br>Receipt|<ol><li>Tests if all the entries get added to the receipt</li><li>Tests proper username and date appears on the bill</li></ol>|<ol><li>Receipt should display the proper details for each reservation type including the costs</li><li>Receipt should be empty if the user has not done any reservation yet</li></ol>|Kulbir<br>kaur| July 11, 2019/ 22:40|<ol><li>Pass</li><li>Fail</li><li>Pass</li><li>Fail</li></ol>|
|  9   | Payment|Tests if all the fields have been accurately filled by the user. This test includes the following sub tests<br><br> <ol><li>Test if any of the fields has been left empty</li><li> Validates if the card number, expiry date and security code are in proper format or not</li></ol>|<ol><li>Displays error message if any of the input fields is left blank</li><li>Display the error message if inputs could not be validated</li><li>Displays payment declined error message and keeps prompting the user to re-enter the inputs, untill payment is successful</li><li>Displays confirmation message on the screen after the payment is successful</li></ol>|kulbir Kaur| July 11, 2019/ 21:50 | <ol><li>Pass</li><li>Fail</li></ol>|
|  10   | Payment<br>Receipt|Tests if all the needed fields are being included in the receipt. This test includes the following sub tests<br><br> <ol><li>After payment is successful, whether the transaction is being stored in the datebase or not</li><li>Enables the user to continue resrvation or log out</li></ol>|<ol><li>Displays transaction related data accurately</li><li>Display the error message if transaction entry could not be stored in transactions_info table</li></ol>|kulbir Kaur| July 11, 2019/ 21:40 | <ol><li>Pass</li><li>Pass</li><li>Pass</li></ol>|
|  11   |Admin<br>Login|<ol><li>Test if credentials are not empty</li><li>Test if credentials are incorrect</li></ol>|Validate and Verify the credentials. If correct, login the user|Nafiza Mann| July 11, 2019/ 13:20|Pass|
|  12   |Admin<br>Home|Test if it links to different modules|Link the control to Reservation, Staff, and Inventory module based on selection|Nafiza Mann| July 11, 2019/ 13:25|Pass|
|  13   |Staff<br>Customization|Test if it adds, remove and update the staff members correctly in database as well as in table|Correctly add, remove and update the staff data in table as well as in database|Nafiza Mann| July 11, 2019/ 13:35|Fail|
|  14   | Room Service| Tests if required fields have been filled and selected, when selecting proceed.This test includes the following sub tests<br><ol><li>Test if required field has been left unfilled.</li><li> Test if username match with database.</li></ol>|<ol><li>Displays error message if any requires field is empty.</li><li>Verifies if the username exits in the database.</li><li>Display the error message if the same username does not exit in database.</li><li>Stores the new data entry in roomService_info table.</li></ol>|Amanpreet Singh| July 11, 2019/ 20:00|  <ol><li>Pass</li><li>Fail</li></ol>|
|  15  | Add Property Inventory| Tests if all required fields have been filled.This test includes the following sub tests<br><br> <ol><li>Test if any of the fields has been left unfilled</li><li>Check if new data stores in  propertyinventory_info table</li></ol>|<ol><li>Displays error message if any of the input fields is left blank</li><li>Continues provoking the user to re-enter the fields, untill Add Property Inventory is successful</li></ol>|Amanpreet Singh| July 11, 2019/ 21:33 | <ol><li>Pass</li><li>Pass</li><li>Pass</li></ol>|
|  16   | New order Inventory|<ol><li>Test if any of the fields has been left unfilled</li><li>Stores the new data entry in  neworderinventory_info table</li></ol>|<ol><li>Displays error message if any of the fields is empty</li><li>Display all orders in seperate table</li><li>Keeps prompting the user to re-enter the inputs, untill Add Property Inventory is successful</li></ol>|Amanpreet Singh| July 11, 2019/ 22:33 | <ol><li>Pass</li><li>Pass</li><li>Pass</li></ol>|
|  17   | Change Inventory|Test if any changes with data has been update</li></ol>|<ol><li>Fetch data from  propertyinventory_info  table</li><li>Displays the update table after edit or delete data.</li><li>Display all orders in seperate table</li></ol>|Amanpreet Singh| July 11, 2019/ 23:33 | <ol><li>Pass</li><li>Pass</li><li>Pass</li></ol>|



***

## Use Cases:

**_Billing System_**

![billing](https://user-images.githubusercontent.com/50968138/61073517-75684600-a3ca-11e9-9348-1eef6aba2865.png)





**_Staff System_**

![staff](https://user-images.githubusercontent.com/50968138/61073641-b2ccd380-a3ca-11e9-9902-c660a253b27e.png)





**_Inventory System_**

![inventory](https://user-images.githubusercontent.com/50968138/61073695-d859dd00-a3ca-11e9-81c0-aa1eb2f91801.png)





**_Admin System_**

![adm](https://user-images.githubusercontent.com/50968138/61073769-fb848c80-a3ca-11e9-9831-2fa5a2790690.png)




***
## Use Case Documentation

### Use Case 5: Billing System
     The billing system keeps track of all the reservation related expenditures and prompts the user to pay the total amount.

This module handles the following operations:
* Displays the bill to the customer with reservation details.
* Store the bill amounts and related details of each user into the database.
* Displays the payment screen that enables the user to enter card details for making online payments.
* Perform validations on the card details entered by the user.
* Store the transaction details into the database.
* Displays the receipt to the user after the payment is made successfully.

### Use Case 9: Staff System
     The staff system manages the data for current staff members.

Admin can perform the following operations:
* Add new staff member(s).
* Delete current staff member(s).
* Update the data of staff member(s).
* List all staff members.


### Use Case 8: Inventory System
The Manage Inventory module covers the process of reservation for the available facilities of the hotel.  
This use case fulfils the following requirements of user:

selecting a reservation type
 List of Inventory
 Add Property Inventory
 Change Inventory
 New Order

Add Property Inventory
Item name
Type 
Number of quantity
Total price of Item
Category 
Unit Price

Change Inventory
Edit Inventory 
Delete Inventory 

New Order
Item
Unit Price
Quantity
Amount


This module has basically three kinds of users: front desk (employee) and the administrator.


### Use Case 1: Admin System
     The admin system manages all the operations in the hotel.

Admin can perform the following operations:
* Make reservations.
* Add new Inventory.
* Place New Orders.
* Update the Inventory.
* Add new staff member(s).
* Delete current staff member(s).
* Update the data of staff member(s).
* List all staff members.




***



## CRC Cards

    The Class Responsibility Collaborator Diagrams for current module are provided below: 

**Admin and Staff System**


[CRC(Admin_Staff).pdf](https://github.com/mannnafiza/Group6_HotelManagementSystem/files/3383399/CRC.Admin_Staff.pdf)



**Billing System**

[CRC.Billing_Payment_Modules.pdf](https://github.com/mannnafiza/Group6_HotelManagementSystem/files/3384981/CRC.Billing_Payment_Modules.pdf)


**Inventory System**

[CRC Maker.pdf](https://github.com/mannnafiza/Group6_HotelManagementSystem/files/3385425/CRC.Maker.pdf)


***

## Metrics and Measurements
To measure the project progress, we have considered
* Number of hours weekly spent on coding ( average 8 hours)


To measure the project accuracy, we have considered
* Number of bugs encountered ( Ratio of number of bugs encountered to the bugs resolved is 4:1

***


## Issues and Bugs

1. In StaffCustomization.java, radio button selection is not captured by listener first time but works fine in updates.
2. For RoomReservation.java, the conflict message is displayed for the date selected (if it exists) but availability condition is not working for the duration for prior booked room.
3. If the same user makes a reservation twice for the same reservation type, billing process only includes the first entry found in the database (still working on how to resolve it).
4. If the user proceeds after choosing cash as the payment mode, program crashes (will be worked on after iteration2).
5. Billing produces the wrong costs in case the user requests the additional service for banquet (sometimes because of null entry in the roomservice_info table)
6.In Room Service, radio button of  meal type  is capturing a null entry.
7. In Room Service, Radio button listener not working for meal type.