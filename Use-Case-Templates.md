## **Use Case Name: Login** ## 
**Brief Description:** 
Display a prompt for the user to input the manager password and username. Display an error message if the input is wrong. Access the the management interface if the input is correct

**Actors:** 
Manager, DataBase

**Pre-conditions:** 
The Manager has navigated to the login display.

**Basic Flow:** 
1. A page is displayed with a prompt requesting an input for the manager username and password.
2. The user inputs the password, username and clicks the login button
3. The login request is then sent to the DataBase.
4. Manager login confirmed.
5. page gets transferred to management interface page.

**Alternate Flows:** X

**Exception Flows:**  
Incorrect username or password.
a. Prompt the user with a message saying the password or the username are incorrect.
b. Return to step 1 in the basic flow

**Post Conditions:** 
The manager is logged in and is viewing the management interface home page.


## Use Case Name: View Orders ## 

**Brief Description:** 
Allows the manager to view borrow orders associated with the warehouse.

**Actors:** 
Manager, DataBase

**Pre-conditions:** 
The Manager is logged into the system.

**Basic Flow:** 
 1. The manager navigates to the "View Orders" section of the management interface.
2. The system retrieves the current borrow orders data from the database.
3. The system displays the borrow orders in chronological order, showing relevant details such as order ID, item name, borrower information, order date, and status.
4. The manager may search for a specific order by entering order details such as order ID, item name, borrower information, or order date.

**Alternate Flows:** X

**Exception Flows:** 
If there are no borrow orders available: 
The system displays a message indicating that there are no borrow orders currently.

**Post Conditions:** 
The manager has successfully viewed the borrow orders.



## Use Case Name: View Inventory ## 

**Brief Description:** 
Allows the manager to view the current inventory items and allows users to view the inventory from the public page.

**Actors:**
Manager, Database

**Pre-conditions:** 
- For the Manager: The manager is logged into the system.
- For the User: The user accesses the public page of the website.

**Basic Flow:**  
1a. Manager: The manager navigates to the "View Inventory" section of the management interface.
1b. User: The user navigates to the “View Inventory” section and the public page.
2a.
   b. The system retrieves the current inventory data from the database.
   c. The system displays the inventory items along with relevant details such as item name,	quantity, kosher status..
3. The user and the manager may choose to:
   	i. View more information about a specific inventory item such as a description and photos.
      ii. Search for a particular item within the inventory.
      Iii. The manager may choose to edit the item.

**Alternate Flows:** X

**Exception Flows:**
If there are no inventory items available:
   i. The system displays a message indicating that the inventory is currently empty.
   ii. The manager or user may choose to return to the dashboard or to the public page.

**Post Conditions:**
The manager\ User has successfully viewed the inventory.







