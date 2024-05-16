## **Name: Login** ## 
### **Brief Description:** ###  Display a prompt for the user to input the manager password and username. Display an error message if the input is wrong. Access the the management interface if the input is correct
### **Actors:** ###  Manager, DataBase
### **Pre-conditions:** ###  The Manager has navigated to the login display.
### **Basic Flow:** ### 
1. A page is displayed with a prompt requesting an input for the manager username and password.
2. The user inputs the password, username and clicks the login button
3. The login request is then sent to the DataBase.
4. Manager login confirmed.
5. page gets transferred to management interface page.
### **Alternate Flows:** ###  X
### **Exception Flows:** ###  
Incorrect username or password.
a. Prompt the user with a message saying the password or the username are incorrect.
b. Return to step 1 in the basic flow
### **Post Conditions:** ###  The manager is logged in and is viewing the management interface home page.
