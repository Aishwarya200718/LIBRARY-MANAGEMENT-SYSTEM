 Library Management System (C)


 Overview
 --------

This is a simple Library Management System developed in the C programming language. The project uses structures, file handling, arrays, and functions to perform basic library operations. Book records are stored permanently using a text file (`books.txt`), so the data is available even after restarting the program.


 Features
 --------

- Display all books.
- Add new books.
- Prevent duplicate Book IDs.
- Search books by name.
- Issue books by ID or Name.
- Return books.
- Fine calculation for late returns.
- Permanent data storage using file handling.
- Automatic loading of saved data.
- Default library books added on first execution.


 Technologies Used
 -----------------

- C Programming
- Structures
- Arrays
- Functions
- File Handling
- String Handling


 Default Books
 -------------

The program automatically adds these books when it runs for the first time:

| Book ID | Book Name | Author |
|---------|-----------|--------|
|101|C PROGRAMMING|Balagurusamy|
|102|DATA STRUCTURES|Reema Thareja|
|103|DBMS|Korth|
|104|OPERATING SYSTEM|Galvin|
|105|MATHEMATICS|R.S. Aggarwal|
|106|PHYSICS|H.C. Verma|


 Functions
-----------

 #Display Books

Shows all books available in the library along with their status.

 #Add Book

Allows the user to add a new book with:
- Book ID
- Book Name
- Author
- Category

 #Search Book

Searches a book using its name.

 #Issue Book

Books can be issued using:
- Book ID
- Book Name

The issue day is stored for fine calculation.

 #Return Book

Returns the issued book and calculates:
- Total days kept
- Late days
- Fine (₹5 per day after 7 days)


 #Data Storage

The program stores all book records in:

books.txt

The data is automatically loaded whenever the program starts.


 Sample Menu
 -----------

===== LIBRARY MANAGEMENT SYSTEM =====

1. Display Books
2. Add Book
3. Search Book
4. Issue Book
5. Return Book
6. Exit


 Concepts Used
 -------------

- Structures
- Arrays
- File Handling
- Functions
- String Functions
- Conditional Statements
- Loops
- User-defined Functions


 Author
 ------

Aishwarya K

B.Tech Computer Science and Engineering -

1st year

Central University of Tamil Nadu