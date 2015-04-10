Welcome to the BookService wiki!

Lab 1 Intro WebAPI 

Question 1

Our MVC lab was using our computer as the server. The BookService project will be hosted in the cloud using Azure.

Question 2

I selected the North Central region for hosting my application/

Question 3

My application is hosted in the cloud.

Lab 2 Controllers and Models


Question 1

The names of my added controllers are BooksController.cs and AuthorsController.cs

Question 2

The database will have 2 tables because I created 2 classes

Question 3

I created a model type for Authors and Books. Aurthors contains columns for ID and a string for author name.

Books contains columns for ID, title, year, price and genre


Lab 3 Seeding the Database

Question 1
The name of the class is Configuration.

Question 2

The name of the method used is Seed

Question 3

The AddorUpdated command is how we make sure that we do not add data twice.

Lab 4 Handeling Entity Relationships

Question 1
SQL queries show up in the output box of the Debug window

Question 2

The method IQueryable<Book> Get Books() controls if the entities are loaded.

Question 3

The column used in this project to connect the Author table and the book table is the AuthorId column. The AuthorId column in the book table would be referred to as the foriegn key because it in not part of the table but references back to the author table.

Question 4

The Entity Framework maps key relationships with the foriegn key concept. 

Question 5

The problem with circular references is that you have data from one table referencing another table and that same data referencing right back to the previous table. This does not allow the data to serialize(storing data) or deserialize(retrive data).

Lab 5 Create Data Transfer Objects (DTOs)

Question 1
The select method says to take an instance the book (b) in my database books and change it into a DTO called BookDTO() that will have six coulumns ID, AuthorName, title, year, price, and genre in LINQ.

Question 2
I have no clue.

Question 3 

The include method brings in a column from another table as part of the data statement.



Lab 6 Introduction to JavaScript

Question 1
Install Package brings in the Knockout framework

Question 2
Knockout is a framework 

Question 3
A view model is a javascript object that that holds the models ( a bucket that holds my model bucket).

Lab 7
Question 1
The attribute makes a one way bind using data-bind

Question 2
The attribute is the <ul> more specifically the <ul class="list-unstyled" data-bind="foreach: books">  with <li>

Question 3
The url is /api/books/

The method is function ajaxHelper(uri, method, data)

Lab 8 

Question 1
 The “<!-- ko -->" manages the details binding

Question 2
The code knows when to display the details by the click feature added to data bind

Question 3

Lab 9 Add Element

Question 1


Question 2


Question 3
The addBook function reads the current values of the data-bound form inputs to create a JSON object. Then it POSTs the JSON object to /api/books.




