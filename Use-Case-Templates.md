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


## Use Case Name: Add Product ## 

**Brief Description:**
This use case describes the process of a manager adding a new product to the system's database.

**Actors:** 
Manager, Database.

**Pre-conditions:**
1. The manager is authenticated, logged-in and has access rights to add products to the system.
2. The system's database is accessible and ready to receive new product information.

**Basic Flow:**
1. The manager accesses the product management interface within the system.
2. The system presents a form or interface for entering product details, including name, description, quantity, category, product picture, dairy or meat and any other relevant information.
3. The manager fills out the required fields and provides accurate product information.
4. The manager uploads any associated images or files related to the product, if applicable.
5. The manager submits the product information to the system.
6. The system validates the entered product details to ensure completeness and accuracy.
7. If the product already exists on the site, the system displays an error.
8. If the validation is successful, the system adds the new product to the database and updates all necessary queues.

**Alternate Flows:**  X

**Exception Flows:**
1. If the manager attempts to add a product with incomplete or invalid information:
   a. The system displays error messages indicating the missing or incorrect fields.
   b. The manager is prompted to correct the errors and resubmit the product information.
2. If there are connectivity issues or database errors during the product addition process:
   a. The system displays an error message indicating the issue.
   b. The manager may be prompted to try again later or contact technical support for assistance.
3. The system displays error when the product already exists in the system.
4.display message when the product has been successfully added.

**Post Conditions:**
1. The new product has been successfully added to the system's database.
2. The system database reflects the addition of the new product, including all relevant product details and identifiers.
3. The manager may proceed to manage or update the newly added product as needed.

## Use Case Name: Remove Product ## 

**Brief Description:** This use case describes the process of a manager removing a product from the system's database.

**Actors:** Manager, Database.

**Pre-conditions:** 
1. The manager is authenticated, logged-in and has access rights to add products to the system.
2. The system's database is accessible and ready to receive new product information.
3. The product exists in the system.

**Basic Flow:**
1. The manager accesses the product management interface within the system.
2. The system displays a list of products available for management.
3. The manager selects the option to remove a specific product.
4. The system prompts the manager to confirm the removal of the selected product.
5. The manager confirms the removal of the product.
6. The system updates the database to remove the selected product.
7. Any associated data or references to the removed product are also updated or deleted as necessary.

**Alternate Flows:** X

**Exception Flows:**
1. If the manager attempts to remove a product that does not exist in the system:
The system displays an error message indicating that the product doesn’t exist.
2. If there are connectivity issues or database errors during the product removal process:
   a. The system displays an error message indicating the issue.
   b. The manager may be prompted to try again later or contact technical support for assistance.
3. display message when the product has been successfully removed.

**Post Conditions:**
1. The selected product has been successfully removed from the system's database.
2. Any associated data or references to the removed product have been appropriately updated (inventory) or deleted.
3. The system database reflects the removal of the product, and it is no longer available for management or display.


## Use Case Name: Update Inventory ## 

**Brief Description:** This use case describes the process of updating the inventory of products in the system's database.

**Actors:** Manager, Database.

**Pre-conditions:**
1. The manager is authenticated, logged in, and has access rights to manage inventory.
2. The system's database is accessible and contains the products whose inventory needs to be updated.
3. The product that needs to be updated exists in the system.

**Basic Flow:**
1. The manager accesses the inventory management interface within the system.
2. The system displays a list of products available for inventory management.
3. The manager selects a product from the list to update its inventory.
4. The system presents a form or interface for the manager to enter the updated inventory count for the selected product.
5. The manager enters the new inventory count for the product.
6. The manager submits the updated inventory information to the system.
7. The system validates the entered inventory count to ensure it is valid and within acceptable limits.
8. If the validation is successful, the system updates the inventory count for the selected product in the database.
9. Any associated data or references to the updated inventory are also updated as necessary.

**Alternate Flows:** X

**Exception Flows:**
1. If the manager enters an invalid inventory count (e.g., negative value, non-numeric characters):
   a. The system displays an error message indicating the issue with the entered inventory count.
   b. The manager is prompted to correct the error and resubmit the inventory information.
2. If there are connectivity issues or database errors during the inventory update process:
   a. The system displays an error message indicating the issue.
   b. The manager may be prompted to try again later or contact technical support for assistance.

**Post Conditions:**
1. The inventory of the selected product has been successfully updated in the system's database.
2. Any associated data or references to the updated inventory have been appropriately updated.
3. The system database reflects the changes to the inventory, and it is now up-to-date.


## Use Case Name: Find Product ## 

**Brief Description:** This use case describes the process of a borrower finding a product to borrow, including verifying the product's availability.

**Actors:** Manager, User, Database

**Pre-conditions:** product have to be exists

**Basic Flow:** 
1. Borrower searches for a product by entering keywords or selecting categories.
2. System displays a list of products matching the search criteria.
3. Borrower selects an item from the list.
4. System verifies the availability of the selected product:
5. If the product is available, the flow continues.
6. If the product is not available, the system notifies the borrower.
7. System displays details of the selected product, including available quantity, borrowing rules, and any additional information.
8. Borrower decides whether to add the product to their order.

**Alternate Flows:** X

**Exception Flows:** If the selected product is not available, the system notifies the borrower.

**Post Conditions:** User has found an product.



## Use Case Name: View Product ## 

**Brief Description:** describes the process of a user viewing details about an product in the system.

**Actors:** Manager, User, Database

**Pre-conditions:** The product exists in the system's database.

**Basic Flow:**
1. The user navigates to the product viewing page.
2. The system retrieves the details of the product from the database.
3. The system displays the product details to the user, including its name, description, availability, and any other relevant information.
4. The user reviews the product details.
5. The user may choose to take further actions, such as renting the product or adding it to a wishlist.

**Alternate Flows:** X

**Exception Flows:** X

**Post Conditions:** The user has successfully viewed the details of the product.



## Use Case Name: Create Order ## 

**Brief Description:** This use case describes the process of a borrower creating a new order to borrow an item from the storage site, including providing valid data and borrowing for a maximum of two days.

**Actors:** Manager, User, Database

**Pre-conditions:**
1. valid data
2. two days maximum

**Basic Flow:**
1. Borrower specifies the borrowing date and time, ensuring that the return date is within two days from the borrowing date.
2. System validates borrowing date and time:
3. If any of the data is invalid, the system notifies the borrower and the use case ends.
4. If the return date is more than two days from the borrowing date, the system notifies the borrower and the use case ends.
5. If all data is valid, the flow continues.

**Alternate Flows:** X

**Exception Flows:** Data Validation Failure:
1. If any of the data provided by the borrower is invalid, the system notifies the borrower and the use case ends.
2. If the return date is more than two days from the borrowing date, the system notifies the borrower and the use case ends.

**Post Conditions:** Order is created successfully.


## Use Case Name: Add Product To Order ## 

**Brief Description:** This use case describes the process of a borrower adding an product to their order, including displaying the available quantity in stock and ensuring the product quantity is available for the selected date.

**Actors:** Manager, User, Database

**Pre-conditions:** Borrower has started creating an order.

**Basic Flow:**
1. Borrower views the available products for borrowing.
2. Borrower selects an product type.
3. System displays the available quantity of the selected product type in stock.
4. Borrower specifies the amount to borrow.
5. System checks if the specified quantity is available for the selected date:
6. If the specified quantity is not available for the selected date, system notifies the borrower and the use case ends.
7. If the specified quantity is available, the flow continues.
8. Borrower confirms adding the product to the order.

**Alternate Flows:** X

**Exception Flows:** 
Quantity Not Available for Selected Date: If the specified quantity of the product is not available for the selected date, the system notifies.
Not enough Quantity from the selected product: If the specified quantity of the product is not available, the system notifies.

**Post Conditions:**
1. product is added to the order.
2. Orders queue and inventory are updated for the added product .



## Use Case Name: Remove Product From Order ## 

**Brief Description:** This use case describes the process of a borrower removing an item from their order before confirming it.

**Actors:** Manager, User, Database

**Pre-conditions:** Borrower has started creating an order & Borrower has items in their order.

**Basic Flow:**
1. Borrower views his current order.
2. Borrower selects an item to remove and its quantity.
3. System validates the item selection:
4. If legal quantity, the flow continues.
5. If not, the system notifies the borrower.
6. Borrower confirms the removal of the item.

**Alternate Flows:** X

**Exception Flows:** If the borrower selected an illegal quantity to remove, the system notifies the borrower.

**Post Conditions:** Item is removed from the order.



## Use Case Name: Place Order ## 

**Brief Description:** This use case describes the process of a borrower placing an order to borrow an item (or items) from the storage site, including providing personal details.

**Actors:** Manager, User, Database

**Pre-conditions:** Borrower has started creating an order & Borrower has items in their order & Borrower has selected an item type and specified the amount to borrow.

**Basic Flow:**
1. Borrower selects an item type and specifies the amount to borrow.
2.  Borrower fills/provides personal details including name, phone number, address and notes(when come to pick up the items he ordered).
3.  System validates the item type and amount entered by the borrower:
4.  If the item type or amount is invalid (i.e., does not exist in the inventory), system will not let him to enter it
5. If the item type and amount are valid, the flow continues.
6. Borrower confirms the order.
7. System validates the order and personal details.
8. System updates the orders queue and inventory for the specified item type and amount.
9. If the item is a projector or Bidurit, the system initiates a payment of 50 shekels (each) - move to the payment page.
10. System sends a mail confirmation to the borrower with borrowing details and return date.

**Alternate Flows:** X

**Exception Flows:**
Personal Details Validation Failure: If the personal details provided by the borrower are invalid, the system notifies the borrower and prompts for correct details.
Mail Notification Failure: If the mail notification fails to send, the system logs the failure and continues processing the order.
Display message when the order is placed successfully.

**Post Conditions:**
1. Order is placed successfully.
2. Orders queue and inventory are updated for the specified item type and amount.
3. Mail confirmation is sent to the borrower




## Use Case Name: Edit Order ## 

**Brief Description:** This use case describes the process of the site owner(manager) editing a borrower's order, including sending mail information to the borrower, updating the orders queue, and updating the inventory.

**Actors:** Manager, User, Database

**Pre-conditions:**
1. Manager is authenticated and logged in.
2. Borrower has placed an order.

**Basic Flow:**
1. Site owner accesses the list of orders.
2. Site owner selects a borrower's order to edit.
3. System validates the order details:
4. If the order is valid and can be edited, the flow continues.
5. If the order cannot be edited (e.g., item is already taken at the specified date, not enough stock, item type does not exist) or order has already been picked up by borrower, system notifies the site owner .
6. Site owner edits the order details (e.g., changes item type, amount, or borrowing date).
7. System updates the orders queue and inventory for the edited order.
8. System sends an mail confirmation to the borrower with the updated borrowing details.

**Alternate Flows:** X

**Exception Flows:** 
Order Validation Failure: If the order cannot be edited due to invalid details or item is already taken on this date, the system notifies the site owner.
display error if order doesn’t exist.
if the order cannot be edited due to a lack of item in stock or order has already been picked up by the borrower, the system notifies the site owner.

**Post Conditions:**
1. Order is edited successfully.
2. Orders queue and inventory are updated for the edited order.
3. Mail confirmation is sent to the borrower.




## Use Case Name: Cancel Order ## 

**Brief Description:** This use case describes the process of a user canceling his order after placing it.

**Actors:** Manager, User, Database

**Pre-conditions:** 
1.The order to be canceled exists in the system's database.
2. manager logged into the system.
3. the user placed the order.

**Basic Flow:**
1. The manager navigates to the orders queue and finds the user’s order.
2. The system retrieves the details of the order from the database.
3. The system displays the order details to the user, including items, dates, and any relevant information.
4. The manager selects the option to cancel the order.
5. The system prompts the manager to confirm the cancellation.
6. The manager confirms the cancellation.
7. The system updates the database to mark the order as canceled.
8. The system updates inventory and order queue information.
9. The system sends a confirmation message to the user that the order has been successfully canceled.

**Alternate Flows:** X

**Exception Flows:**
1. If the order does not exist in the database: The system displays an error message indicating that the order cannot be found.
2. If there are connectivity issues or database errors during the cancellation process:
   a. The system displays an error message indicating the issue.
   b. The manager may be prompted to try again later or contact support for assistance.
3. order has been successfully canceled.

**Post Conditions:**
1. The user’s order has successfully been canceled.
2. The system database reflects the canceled status of the order.
3. Any relevant inventory or queue information is updated accordingly.
4. The user gets an mail for canceling his order.


## Use Case Name: Payment With PayBox ## 

**Brief Description:** This use case describes the process of a user making a payment through PayBox.

**Actors:** Manager, User, Database, PayBox DB

**Pre-conditions:** 
The user added a projector/bidurit to his order.
The user has initiated a payment process.
The system is integrated with PayBox for payment processing.

**Basic Flow:**
1. The user selects the items/services they wish to purchase and proceeds to checkout.
2. The system calculates the total amount to be paid.
3. The user scanthe PayBox QR.
4. The system generates a payment request containing the total amount and sends it to PayBox.
5. PayBox processes the payment request securely using the user's chosen payment method (credit/debit card, PayPal, etc.).
6. PayBox communicates the payment status (success or failure) back to the system.
7. The system updates the order status in the database based on the payment status received from PayBox.
8. If the payment is successful, the system generates an invoice for the user's records.
9. The system sends a confirmation mail to the user with details of the transaction and the purchased items/services.

**Alternate Flows:** X

**Exception Flows:**
1. Payment Failure:
   a. If the payment fails (e.g., insufficient funds, declined transaction), PayBox communicates the failure status to the system.
   b. The system displays an error message to the user indicating the payment failure and prompts the user to try again or use a different payment method.
2. If the payment is successful, a mail will be sended to the client.

**Post Conditions:**
1. The user has successfully completed the payment process through PayBox.
2. The order status and payment details are updated in the system's database.
3. If the payment is successful, the user receives a confirmation email with transaction details.



## Use Case Name: Donate ## 

**Brief Description:** This use case describes the process of a user making a donation through PayBox QR.

**Actors:** Manager, User, Database, PayBox DB

**Pre-conditions:**
1. The QR code appears on the site.
2. The user has access to the donation feature within the system.
3. The system is integrated with PayBox QR for donation processing.

**Basic Flow:**
1. The user navigates to the donation section of the system.
2. The system presents the user with options to select the donation amount or enter a custom amount.
3. The user selects the desired donation amount or enters a custom amount.
4. The system displays a PayBox QR code containing the donation information, including the amount and donation recipient.
5. The user scans the PayBox QR code using their mobile device.
6. The PayBox app or web page opens, displaying the donation details.
7. The user confirms the donation within the PayBox interface.
8. PayBox processes the donation transaction securely.
9. The system receives confirmation of the donation transaction from PayBox.
10. The system updates the database to record the donation, including the amount, user details, and transaction ID.
11. The system sends a confirmation message to the user & manager acknowledging the successful donation.

**Alternate Flows:** X

**Exception Flows:**
If there are connectivity issues or errors during the donation process:
   a. The system displays an error message indicating the issue.
   b. The user may be prompted to try again later or use an alternative donation method.

**Post Conditions:**
1. The user has successfully made a donation through PayBox QR.
2. The system database reflects the recorded donation transaction.
3. A confirmation message is sent to the user acknowledging the donation.







