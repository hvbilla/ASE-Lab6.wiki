# Lab-6
# Topic:Node.js
## **Team members:**
* Sai Harshavardhan Maddula
* Raj Marri
## **Aim:** Create an CRUD API for customers 

## **Result:**
### **App.js:**
Here we have learnt to create new API for customer data. In the app.js we can create the all the commands, which we use. For ex: add, update etc., The variable format declaration also stated in this file. This page internally uses the Yargs.js

 ![](https://github.com/hvbilla/ASE-Lab6/blob/master/Documentation/appjs.JPG)

### **Notes.js:**
The commands in the app.js will call the functions of notes.js internally. All the function’s core logic will be written in the Notes.js and it will be maintained Note app. Here, in the below diagram, we can see the logics for each and every operation.

![](https://github.com/hvbilla/ASE-Lab6/blob/master/Documentation/notejs.JPG) 

### **Add a customer:**  node app.js add –var1 XX --var2 XX --var3 XX --var4 XX
The above command will be used to create anew customer. “var” are the varibles that can be given as the details for the customer. It varies according to the requirement.

 ![](https://github.com/hvbilla/ASE-Lab6/blob/master/Documentation/add.JPG)

### **List out**: node app.js List
This command helps to retrieve all the data that is stored and displays them in console.
 
![](https://github.com/hvbilla/ASE-Lab6/blob/master/Documentation/list.JPG)

### **Read a customer details**: node app.js read var1 XX
By taking the details it retrieves that particular record and display them on the screen.
 
![](https://github.com/hvbilla/ASE-Lab6/blob/master/Documentation/read.JPG)

### **Update a customer**: node app.js update –var1 ZZ --var2 XX --var3 XX --var4 XX
It updates the data of a particular (ZZ) record that given as input.
 
![](https://github.com/hvbilla/ASE-Lab6/blob/master/Documentation/updation.JPG)

Remove a Customer: node app.js remove var1 XX
It removes the particular (XX) record, that is given by the user. 

![](https://github.com/hvbilla/ASE-Lab6/blob/master/Documentation/remove.JPG)
 


