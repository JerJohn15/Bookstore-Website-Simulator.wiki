#Test Plan for Bookstore-Website-Simulator

##Introduction

This document is a test plan for the Bookstore-Website-Simulator. The tests I will perform are unit tests, using the JUnit testing framework. Based on the [Design Plan] (https://github.com/JerJohn15/Bookstore-Website-Simulator/wiki/Design-Plan) that was created, I have identified as many areas as I could where  test cases could be created:

**User Requirements**

- A user must have the ability to login to an existing account and register a new account from a database.

- A user must have the ability to navigate through the application by entering specific commands, as specified from menus within the program.

- A user must have the ability to enter in a account balance.

- A user must have the ability to search and retrieve a book result from within the database.

- A user must have the ability to checkout searched books contained on a database.


**Functional Requirements**

- The database should search for an existing user's Username and Password.

- The database should be able to delete, add, and search for a book from the database.

- The application should verify for an invalid username and password from an existing
user wanting to login.

- The application should verify if an invalid character has been entered (i.e. the user enters in a letter for the account balance instead of a number).

- The application should display both *.txt* files containing the menus for the Home Menu and Checkout Menu.

- The application should go back to either the main menu, checkout menu, or a previous menu specified by the command prompts in the interface.

Right now, I only want to focus on tests for manipulating the database using the CRUD concept (Create, Read, Update, and Delete). The test cases will follow this outline:

- Search for an existing username

- Add a new user to the System

- Update a user's account balance

- Delete all user's books from their checkout cart

These will be explained in more detail, in the coming sections.

**Note**: This document may be updated in the future should I plan on incorporating more test cases for the other features I have outlined above.

##Scope

###General

The tests, which I plan on creating, can be broken down into two categories: **User** and **Functional** tests. The User tests, are those which can be performed by way of user input (ex. Typing in a username and password, account balance, or any other command as specified by the program ), while the Functional tests, consists of tests which are done behind-the-scenes (validating a user's credentials, calculating a total price for purchasing books, ... , etc.). You can think of these tests as front-end and back-end tests.


###Tactics

Both **User** and **Functional** tests follow this criteria:


1. Type an option in the menu

2. Check that the proper action has been performed


##Testing Strategy

These tests will be performed within a single file, *BookstoreTests.java*, containing three classes: *BookstoreTests*, *UserTests*, and *FunctionalTests*. The latter two classes are nested classes, also known as inner classes, within the BookstoreTests class. Within these nested classes will be the methods used to handle the unit tests for both category of tests.

Most of the front-end of this application involves the user interacting with the application by way of user-inputted  commands. Just about all of the methods I have created for handling these commands are either **void**, or do not accept parameters inside them, which makes performing tests inside them difficult. Because I do not want to alter the original code, in order to create tests on this application, I will have to reproduce certain methods.

The idea is to reproduce the methods, with parameters and return values, so that the data passed in can be used for the database (ex. adding a username),  and the returned data can be used for assertions. The methods that will be reproduced are: *handleLogin*, *handleRegistration*, *changePayment*, and *handleCheckout* from the **Menus** class. Also, I will be using the *DB*, *DataSource*, and *cashRegister* classes to assist in the back-end process of accessing the database and calculating any monetary values.  



###Unit Testing

####Definition

To perform these tests requires knowledge of the Java programming language, SQL queries, and the ability to troubleshoot and configure software. You will also need to download and install the latest versions of JUnit and JDK.

####Methodology

###Test Cases

Tests to be performed first:

1) Search for user's login

-

Test Case(s) | Steps | Expected Results | Status (Pass/Fail)
--------------|-------|------------------|-------
**Test Case** | **1.0 Connect to the Database** |
1) | Check that MySQL database connection has been established | |
2) | Check that Database Admin can access the database | |
**Test Case** | **1.1 Logging in an Existing User** |
1) | Enter in a username and password. |   An existing user's username and password is validated in the database |
**Test Case** | **1.2 Registering as a New User** |
2) | Enter in a username and password. | A new user's username and password should be added to the database |  
**Test Case** | **1.3 Adding an account balance** |
3) | Enter in a account balance. | An account balance should be added to the database |
**Test Case** | **1.4 Emptying out a checkout cart** |
4) | Enter in the command 'c' to delete all books from a user's checkout cart | The checkout cart for this user should be deleted. | 

###Demo

Coming Soon.
