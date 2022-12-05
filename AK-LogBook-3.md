# CO550 LogBook 3 (20%)

## Task 1 Razor Pages Movies (8 Marks)

Complete Step 1-3 of the ASP.NET Core Razor Pages Movies tutorial here:

[ASP.NET Core 6.0 Razor Pages Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/razor-pages/?view=aspnetcore-6.0)     

Provide suitable evidence in the form of screenshots that you have:

1. Successfully created a Razor Pages App
2. Added a model
3. Scaffolded the model 
4. Added your 3 favourite movies

Screenshot your code and working UI where appropriate

[Link to Github Repository](https://github.com/Akes08/CO550-Web-App/tree/main/ASP-Razor-Movies)

**Screenshot 1**
![Screenshot 1](https://github.com/Akes08/CO550-Web-App/blob/main/ASP-Razor-Movies/images/Screenshot1.PNG)

**Screenshot 2**
![Screenshot 2](https://github.com/Akes08/CO550-Web-App/blob/main/ASP-Razor-Movies/images/Screenshot2.PNG)

**Screenshot 3**
![Screenshot 3](https://github.com/Akes08/CO550-Web-App/blob/main/ASP-Razor-Movies/images/Screenshot3.PNG)

**Screenshot 4**

![Screenshot 4](https://github.com/Akes08/CO550-Web-App/blob/main/ASP-Razor-Movies/images/Screenshot4.PNG)

**Screenshot 5**

![Screenshot 5](https://github.com/Akes08/CO550-Web-App/blob/main/ASP-Razor-Movies/images/Screenshot5.PNG)
 
## Task 2 MVC Movies (8 Marks)

Complete Step 1-2 of the ASP.NET Core MVC Movies tutorial here:

[ASP.NET Core 6.0 MVC Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/first-mvc-app/start-mvc?view=aspnetcore-6.0&tabs=visual-studio)     

Provide suitable evidence in the form of screenshots that you have:
1. Created an MVC App
2. Added and model
3. Scaffolded a model
4. Added your three favourite movies

[Link to Github Repository](https://github.com/Akes08/CO550-Web-App/tree/main/MvcMovie)

**Screenshot 1**
![Screenshot 1](https://github.com/Akes08/CO550-Web-App/blob/main/MvcMovie/images/core-web.PNG)

**Screenshot 2**

![Screenshot 2](https://github.com/Akes08/CO550-Web-App/blob/main/MvcMovie/images/model.PNG)

**Screenshot 3**
![Screenshot 3](https://github.com/Akes08/CO550-Web-App/blob/main/MvcMovie/images/database.PNG)

**Screenshot 4**
![Screenshot 4](https://github.com/Akes08/CO550-Web-App/blob/main/MvcMovie/images/scaffold.PNG)

**Screenshot 5**
![Screenshot 5](https://github.com/Akes08/CO550-Web-App/blob/main/MvcMovie/images/seeded-database.PNG)

## Task 3 Razor Pages Contoso (10 marks)

Complete Step 1 of the ASP.NET Core Razor Pages tutorial here:

[ASP.NET Core 6.0 Razor Pages Contoso Tutorial ](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/intro?view=aspnetcore-6.0&tabs=visual-studio)

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

[Link to Github](https://github.com/Akes08/CO550-Web-App/tree/main/ASP_RazorContoso)

**Screenshot 1**
![Screenshot 1](https://github.com/Akes08/CO550-Web-App/blob/main/ASP_RazorContoso/Images/core_web.PNG)

**Screenshot 2**
![Screenshot 2](https://github.com/Akes08/CO550-Web-App/blob/main/ASP_RazorContoso/Images/Model.PNG)

**Screenshot 3**

![Screenshot 3](https://github.com/Akes08/CO550-Web-App/blob/main/ASP_RazorContoso/Images/Scaffolding.PNG)

**Screenshot 4**
![Screenshot 4](https://github.com/Akes08/CO550-Web-App/blob/main/ASP_RazorContoso/Images/Contoso_homepage.PNG)

## Task 4 MVC Contoso (10 marks)

Complete Step 1 of the ASP.NET Core MVC Contoso tutorial here:

[ASP.NET Core 6.0 MVC Contoso Tutorial](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/intro?view=aspnetcore-6.0)

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database 

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

[Link to Github Repository](https://github.com/Akes08/CO550-Web-App/tree/main/ASP-MVC-Contoso)

**Screenshot 1**
![Screenshot 1](https://github.com/Akes08/CO550-Web-App/blob/main/ASP-MVC-Contoso/images/core_web.PNG)

**Screenshot 2**

![Screenshot 2](https://github.com/Akes08/CO550-Web-App/blob/main/ASP-MVC-Contoso/images/scaffolding.PNG)

**Screenshot 3**
![Screenshot 3](https://github.com/Akes08/CO550-Web-App/blob/main/ASP-MVC-Contoso/images/database.PNG)


## Question 5 (1 mark)

Explain one benefit of using the Entity Framework (EF) approach instead of direct database querying?

The main benefit of EF compared with direct database is developer productivity. The Entity Framework enables developers to work with data in the form of domain-specific objects and properties. This way they don't have to concern themselves with the underlying database tables and columns where this data is stored.

## Question 6 (6 marks)

Research the following concepts and explain in your own words what they are and how they differ from each other 
- Database First
- Model First
- Code First

(Reference: https://msdn.microsoft.com/en-us/library/ms178359.aspx#dbfmfcf)

Database First - This allows you to reverse engineer a model from an existing database. The model is stored in an EDMX file and can be viewed and edited in the Entity Framework Designer. The classes that you create are automatically generated from the EDMX file.

Model First - This allows you to create a new model using the Entity Framework Designer and then generate a database schema from the model. This means a data model is made before having a database. The model is stored in an EDMX file and can be viewed and edited in the Entity Framework Designer.

Code First - This allows you to define your model using C#. Code first migrations is much more effective because your database schema is fully based on your code models, and also has a form of version controlling things like your source code which allows you to version your database.

## Question 7 (2 mark): 

Which of the approaches in question 3 are we using in the ASP.NET Razor Pages tutorial (from Task 1)?

In task 1 Model First is used a data model is made before a database is created.