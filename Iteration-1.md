## Use Case Documentation
### Use Case 2: The login and registration module
     The login module involves taking input from the user and verifying it from the hotel's database.
This use case performs the following tasks:
   * Prompts the user to fill the login credentials
   * Contains a link to reach the registration screen, in case the user is new to hotel's website
   * Contacts the Validate class to check if no input field is left blank and password meets its minimum requirements
   * Contacts the Authenticate class to verify the entered credentials
   * Cancel button to clear all the input fields  
   * Takes the user to reservation screen upon successful login
### 
     The registration module involves taking input from the user and storing it into the hotel's database upon validation.
This use case performs the following tasks:
   * Prompts the user to fill the registration credentials
   * Contains a link to reach the home(login) screen, in case the user already has an account
   * Contacts the Validate class to check if no input field is left blank and password meets its minimum requirements
   * Contacts the Authenticate class to verify the uniqueness of username
   * Stores the user's profile into the database
   * Cancel button to clear all the input fields  
   * Takes the user to home(login) screen upon successful login

      The Home(Login) and Registration modules make use of Validate, Authenticate and DBHelper class to perform its operations.

### Use Case 4: Reservation Module  

    The Reservation module covers the process of reservation for the available facilities of the hotel.  
This use case fulfils the following requirements of user:
   * selecting a reservation type
       + Restaurant
       + Rooms
       + Banquet
       + Meeting Halls
   * Select the stay duration
       + Number of days
       + Number of Hours
       + Date (from)
   * Choose Meal Inclusive/Exclusive
       + Choose Meal Type Veg/Non-Veg (in case of a restaurant)
   * Choose Additional Services
   
This module has basically three kinds of users: customer, front desk (employee) and the administrator.


### Use Case 7: Room Service Module
### The Room Service Module covers the process of the available room service facilities at the hotel.  
This use case fulfills the following requirements of the user:
* user information
   + user name
   + Room Number
 * Choose Service type
   + Choose Meal 
   + Housekeeping
 * When service requires
    + Time (Minutes)

This module has basically two kinds of users: customer, front desk.


***



## CRC Cards

    The Class Responsibility Collaborator Diagrams for current module are provided below:  
      
**Login, Registration, Validate, AUthenticate and DBHelper Classes**
[CRC.Login_Registration_Validate_Authenticate_DBHelper.pdf](https://github.com/mannnafiza/Group6_HotelManagementSystem/files/3312895/CRC.Login_Registration_Validate_Authenticate_DBHelper.pdf)

**Reservation Module**  
[CRC Reservation.pdf](https://github.com/mannnafiza/Group6_HotelManagementSystem/files/3312111/CRC.Reservation.pdf)

**Room Service**  
[CRC.Maker.pdf](https://github.com/mannnafiza/Group6_HotelManagementSystem/files/3313230/CRC.Maker.pdf)

    





***


## Metrics and Measurements
### Persistent Data Objects
    The "username" is shared among all the classes. As soon as the class initiates, it fetches the current user and proceed. 
Presently there is just one data object to be used as persistent one.  

### Number of Hours Worked
   Since the start of the project, it took average 4 hours per day.

### Bugs and conflicts
   1. What if same user reserves for multiple times.
   2. Just checks whether the password exists in the database or not instead of matching the password for a specific username.
   3. Should verify the password only if the username is successfully verified first, right now verifying both at the same time.
  
**GOAL**: To achieve a fully working reservation for properly logged in user with room service (if required)  
**GOAL ACHIEVE?**: _little behind_  as:
   * availability check for reservation is pending.
   * admin and employee credentials need to set up.   
    
 




***


## Activity Diagrams
### Login Module
![LoginActivityDiagram](https://user-images.githubusercontent.com/50970066/59883377-b3dd8880-9369-11e9-8f92-30990dbfe662.png)

### Registration Module
![RegistrationActivityDiagram](https://user-images.githubusercontent.com/50970066/59919998-e923be00-93dd-11e9-8355-42e05cc92d8e.png)

### Validate Class 
![ValidateActivitydiagram](https://user-images.githubusercontent.com/50970066/59896057-ddafa300-939b-11e9-80c8-0cfff7bd25b8.png)

### Authenticate Class
![AuthenticateActivityDiagram](https://user-images.githubusercontent.com/50970066/59896067-e3a58400-939b-11e9-82eb-fa5eaa5c6623.png)

### Reservation Module
   ![Activitydiagram1](https://user-images.githubusercontent.com/50968138/59882910-5a288e80-9368-11e9-92ca-41ecadf0a746.png)

### DBHelper Class
![DBHelperActivityDiagram](https://user-images.githubusercontent.com/50970066/59887823-b6e07500-9379-11e9-8ffc-3afc4d869fa1.png)

### Room Service

![Sysmlactivitydiagram1](https://user-images.githubusercontent.com/50972639/59899896-47837900-93ab-11e9-83cd-781ac2eeefaf.png)



***


## State Diagrams
### Home Module
![Homestatediagram](https://user-images.githubusercontent.com/50970066/59896176-5ca4db80-939c-11e9-9993-dce333cd590c.png)

### Registration Module
![RegistrationStateDiagram](https://user-images.githubusercontent.com/50970066/59896448-7eeb2900-939d-11e9-8c30-f7664d4dceb0.png)

### Validate Class
![ValidateStateDiagram](https://user-images.githubusercontent.com/50970066/59897085-e73b0a00-939f-11e9-93da-4c0bcd9cb170.png)

### Authenticate Class
![AuthenticateStateDiagram](https://user-images.githubusercontent.com/50970066/59897387-4a796c00-93a1-11e9-8c5f-bceec777314b.png)

### DBHelper Class
![DBHelperStateDiagram](https://user-images.githubusercontent.com/50970066/59898039-1784a780-93a4-11e9-9627-40a154a531f4.png)

### Reservation Module
_Reservation.java_  
  


![Statemachinediagram2](https://user-images.githubusercontent.com/50968138/59882221-7aefe480-9366-11e9-9214-92408a4e52b7.png)    
  


_(Room/Meeting/Restaurant/Banquet)Reservation.java_   

![Statemachinediagram1](https://user-images.githubusercontent.com/50968138/59882539-57796980-9367-11e9-94ab-e7e4008cfb60.png)  

 
  
_Room/Meeting/Banquet/Restaurant.java_  

![Statemachinediagram3](https://user-images.githubusercontent.com/50968138/59882482-331d8d00-9367-11e9-84f1-467fdb0cb31f.png)


### Room Service

![Activitydiagram1](https://user-images.githubusercontent.com/50972639/59900570-8ca8aa80-93ad-11e9-813c-a96f121ba49a.png)



