# Iteration 2

## State Machine Diagrams

For State Diagrams, Click the link below:

[[State Diagram|State Diagrams]]




***


## Sequence Diagrams



***


## Risk Register

| S.No |    Risk    |   Probability   |   Impact   |   Mitigate   |   Monitored   |   Assigned To   |   Monitoring   |
|:---: |----------|:---:|------------|--------------|---------------|:---:|----------------|
|  1   | Wamp Server goes down| 1     |no database connectivity|  |               |  team           |                |
|  2   | Privacy Concerns |  2        | information leakage |     |               |                 |                |
|  3   | System Configuration Varies|3| System execution problem  |               |                 |                |
|  4   | Implementation of all use cases|1| Loose Marks | Task Scheduling|July 10, 2019| Nafiza     |   July 11, 2019|
|  5   |

***


## Blackbox Testing

<table><b>
<tr><td>S.no</td>
    <td>Test Name</td>
    <td>Test Description</td>
    <td>Expected Output</td>
    <td>Verified By</td>
    <td>Date/Time</td>
   <td>Pass/Fail</td></tr></b>
<tr>
<td>1</td>
<td>RoomReservation</td>
<td>Tests if all the fields are selected, when selecting confirm. This test includes the following sub tests<br><br> <ol><li>Test if all fields are selected</li><li>Checks the availability for room</li><li>Checks the availability for room for stay duration of booked room</li></ol></td>
<td><ol><li>Shows the message to enter room type, date, stay duration, meal</li><li>Display the message if room is occupied for same date</li><li>Display the message to the user if room is occupied for same date</li></ol></td>
<td>Nafiza</td>
<td>July 11, 2019/ 12:52</td>
<td>Pass</td>
</tr>
</table>


| S.No |   Test Name   |    Test Description   |   Expected Output   |   Verified By   |   Date/Time  |   Pass/Fail   |
|:---:|---------------|---------------------------|-------------------------|-------------------|--------------|-------------|
|  1   | Room<br>Reservation|Tests if all the fields are selected, when selecting confirm. This test includes the following sub tests<br><br> <ol><li>Test if all fields are selected</li><li>Checks the availability for room</li><li>Checks the availability for room for stay duration of booked room</li></ol>|<ol><li>Shows the message to enter room type, date, stay duration, meal</li><li>Display the message if room is occupied for same date</li><li>Display the message to the user if room is occupied for same date</li></ol>|Nafiza Mann| July 11, 2019/ 12:49 | <ol><li>Pass</li><li>Pass</li><li>Fail</li></ol>|
|  2   |Banquet<br>Reservation|<ol><li>Check Availability for banquet for date selected</li><li>Test if all the fields are selected</li></ol>|<ol><li>Display the message for already reserved</li><li>Display the message to enter the empty field(s)</li></ol>|Nafiza Mann | July 11, 2019/ 12:57 |Pass|
|  3   |Meeting<br>Reservation|<ol><li>Check Availability for meeting hall for date selected</li><li>Test if all the fields are selected</li></ol>|<ol><li>Display the message for already reserved</li><li>Display the message to enter the empty field(s</li></ol>|Nafiza Mann|July 11, 2019/ 13:05 |Pass|
|  4   |Restaurant<br>Reservation|Test if all the fields are selected|Display the message to enter the empty field(s)|Nafiza Mann|July 11, 2019/ 13:15|Pass|
|  5   |Admin<br>Login|<ol><li>Test if credentials are not empty</li><li>Test if credentials are incorrect</li></ol>|Validate and Verify the credentials. If correct, login the user|Nafiza Mann| July 11, 2019/ 13:20|Pass|
|  6   |Admin<br>Home|Test if it links to different modules|Link the control to Reservation, Staff, and Inventory module based on selection|Nafiza Mann| July 11, 2019/ 13:25|Pass|
|  7   |Staff<br>Customization|Test if it adds, remove and update the staff members correctly in database as well as in table|Correctly add, remove and update the staff data in table as well as in database|Nafiza Mann| July 11, 2019/ 13:35|Pass(but some issues with radio button selection)|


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
     The billing system .

### Use Case 9: Staff System
     The staff system manages the data for current staff members.

Admin can perform the following operations:
* Add new staff member(s).
* Delete current staff member(s).
* Update the data of staff member(s).
* List all staff members.


### Use Case 8: Inventory System
     The inventory system .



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



**Inventory System**



***

## Metrics and Measurements


***


## Issues and Bugs

1. In StaffCustomization.java, radio button selection is not captured by listener first time but works fine in updates.
2. For RoomReservation.java, the conflict message is displayed for the date selected (if it exists) but availability condition is not working for duration for prior booked room.
