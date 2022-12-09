# CO550 LogBook 4 (20%)
## Question 1 (4 marks) Scaffolding
 
Research and explain what ASP.NET Scaffolding is and why it is useful

ASP.NET Scaffolding is using Models to generate other components of Web Applications such as MVC Controllers and Views, Razor Pages, and API Endpoints, this is useful as it means that developers don't have to set up as many back-end systems and as the code that is generated will work 99% it decreases the amount of code that needs to be error checked and debugged, which is very helpful.

## Task 2 (8 marks) – Showing Related Data

[Part 2, Razor Pages Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-6.0)     
[Part 2, MVC Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-6.0)

Modify the Student Details page so that it shows the student details together with
their enrolled course details on the one page/view

[Code Link - Razor Pages](https://github.com/DeathsCookie/LogBookTasks/tree/master/ContosoUniversity%20-%20LogBook%204%20Part%203)
[Code Link - MVC Pages](https://github.com/DeathsCookie/LogBookTasks/tree/master/MVCUniversity)

Razor Proof<br />
Proof of Grades<br />
![SS1](https://github.com/DeathsCookie/LogBookTasks/blob/master/Images/RazorPagesContoso/GradedDetails.PNG)
MVC Proof<br />
Proof of Grade<br />
![SS2](https://github.com/DeathsCookie/LogBookTasks/blob/master/Images/MVCUniversity/MVCGradeProof.PNG)

## Question 3 (4 marks) Overposting

Explain what over posting is and how to protect against it.

Overposting is when hackers try to submit more data then is meant to be to insert data into model properties that are not meant to Inputted or Editted. This can be stopped by using viewmodels to keep a space between the actual database models and the ones that the database uses, you can also use a properties that isn't used and if it is then its an invalid request and should not be executed, and another way is to do server-side checks and make sure that everything is valid and in the correct format but also from a valid request.

## Task 4 (20 marks) – Sort, Filter, Paging and Group

Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages)

Provide evidence for the following in the form of screenshots:

-	Sorting students
-	Searching or filtering students
-	Paging the student results
-	Student statistics page

[Code Link](https://github.com/DeathsCookie/LogBookTasks/tree/master/ContosoUniversity)

Proof of Sorting<br />
![SS1](https://github.com/DeathsCookie/LogBookTasks/blob/master/Images/RazorPagesContoso/SortByEnrollment.PNG)<br />
Proof of Searching<br />
![SS2](https://github.com/DeathsCookie/LogBookTasks/blob/master/Images/RazorPagesContoso/Search%20feature.PNG)<br />
Proof of Paging<br />
![SS3](https://github.com/DeathsCookie/LogBookTasks/blob/master/Images/RazorPagesContoso/SearchListLB4.PNG)<br />
Proof of Student Body Statistics
![SS4](https://github.com/DeathsCookie/LogBookTasks/blob/master/Images/RazorPagesContoso/StudentBodyStats.PNG)<br />

## Task 5 (20 marks) – Tutorial Work

[Complete the steps outlined on the ASP.NET Razor Pages tutorial – Part 4:](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/migrations?view=aspnetcore-6.0&tabs=visual-studio)

•	Migrations
•	Create a complex data model

Provide evidence of the following in the form of screenshots:

Migrations:
-	Database successfully dropped
-	Initial migration successfully created

[Complex Data Models Part 5:](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/complex-data-model?view=aspnetcore-6.0&tabs=visual-studio)      
-	Demonstrate the addition of data annotations on the model
-	Show that times are no longer visible on the Student listings for “Enrollment date”
-	Show client-side validation working on the Create New Student page
-	Successfully create and apply a new database migration
-	Update existing entities and create all new entities specified in tutorial
-	Seed the database with new data, create a new migration and apply it using the “Drop and Re-create database” approach


Proof of Database Dropped and Migrated<br />
![SS1](https://github.com/DeathsCookie/LogBookTasks/blob/master/Images/RazorPagesContoso/InitialMigrationFirst.PNG)
![SS2](https://github.com/DeathsCookie/LogBookTasks/blob/master/Images/RazorPagesContoso/InitialMigrationSecond.PNG)

Proof of Additional Annotations
![SS3](https://github.com/DeathsCookie/LogBookTasks/blob/master/Images/RazorPagesContoso/AnnotatedModel.PNG)

Proof of No Times
![SS4](https://github.com/DeathsCookie/LogBookTasks/blob/master/Images/RazorPagesContoso/NoTimeForStudents.PNG)

Proof of Client Side Validation
![SS5](https://github.com/DeathsCookie/LogBookTasks/blob/master/Images/RazorPagesContoso/ClientSideValidation.PNG)

Proof of Database Migration, Drop & Recreated<br />
Had to drop database twice
![SS6](https://github.com/DeathsCookie/LogBookTasks/blob/master/Images/RazorPagesContoso/DatabaseDroppedSuccessfully.PNG)
![SS7](https://github.com/DeathsCookie/LogBookTasks/blob/master/Images/RazorPagesContoso/DatabaseRecreated.PNG)

