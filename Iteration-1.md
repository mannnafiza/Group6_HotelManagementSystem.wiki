## Use Case Documentation
### Use Case 2: Login Module 
    The login and registration module 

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
       + Choose Meal Type Veg/Non-Veg (in case of restaurant)
   * Choose Additional Services
   
This module has basically three kinds of users: customer, front desk (employee) and the administrator.


### Use Case 7: Room Service Module





***



## CRC Cards

    The Class Responsibility Collaborator Diagrams for current module are as follows:  
        [CRC Card ](https://drive.google.com/file/d/1XeKw8qam8XB0ICcRam8nYNqOc8xfq9cz/view?usp=sharing)
    





***


## Metrics and Measurements
### Persistent Data Objects
    The "username" is shared among all the classes. As soon as the class initiates, it fetches the current user and proceed. 
Presently there is just one data object to be used as persistent one.  

### Number of Hours Worked
   Since the start of the project, it took average 4 hours per day.

### Bugs and conflicts
   1. What if same user reserves for multiple times.
   2.   
  
**GOAL**: To achieve a fully working reservation for properly logged in user with room service (if required)  
**GOAL ACHIEVE?**: _little behind_  as:
   * availability check for reservation is pending.
   * admin and employee credentials need to set up.   
    
 




***


## Activity Diagrams
### Reservation Module
   ![Reservation Activity Diagram]https://ufile.io/mximgbz4  
   ![]https://raw.githubusercontent.com/mannnafiza/CSIS3275Week4Demo/master/doc/pic.png?token=AME3MSWRDE6CNS3E2BFXJ3247LTP6   



