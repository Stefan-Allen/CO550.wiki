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

[LINK TO YOUR GITHUB CODE](https://github.com/Stefan-Allen/CO550/tree/main/Stefan-Logbook/LogBook3(1)/Logbook%203(1)) 

![Screenshot1](https://github.com/Stefan-Allen/CO550/blob/main/Stefan-Logbook/Logbook3SS/Screenshot%202022-11-25%20161723.png)
![Screenshot2](https://github.com/Stefan-Allen/CO550/blob/main/Stefan-Logbook/Logbook3SS/Screenshot%202022-11-25%20161711.png)
![Screenshot3](https://github.com/Stefan-Allen/CO550/blob/main/Stefan-Logbook/Logbook3SS/Screenshot%202022-11-25%20161703.png)

 
## Task 2 MVC Movies (8 Marks)

Complete Step 1-2 of the ASP.NET Core MVC Movies tutorial here:

[ASP.NET Core 6.0 MVC Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/first-mvc-app/start-mvc?view=aspnetcore-6.0&tabs=visual-studio)     

Provide suitable evidence in the form of screenshots that you have:
1. Created an MVC App
2. Added and model
3. Scaffolded a model
4. Added your three favourite movies

Screenshot your code and working UI where appropriate

[LINK TO YOUR GITHUB CODE](https://github.com/Stefan-Allen/CO550/tree/main/Stefan-Logbook/LogBook3(2)/WebApplication1)

![Screenshot1](https://github.com/Stefan-Allen/CO550/blob/main/Stefan-Logbook/Logbook3SS/Screenshot%202022-11-25%20164034%203%202%201.png)
![Screenshot2](https://github.com/Stefan-Allen/CO550/blob/main/Stefan-Logbook/Logbook3SS/Screenshot%202022-11-25%20164054%203%202%202.png)
![Screenshot3](https://github.com/Stefan-Allen/CO550/blob/main/Stefan-Logbook/Logbook3SS/Screenshot%202022-11-25%20164107%203%202%203.png)
![Screenshot4](https://github.com/Stefan-Allen/CO550/blob/main/Stefan-Logbook/Logbook3SS/1.png)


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

[LINK TO YOUR GITHUB CODE](https://github.com/Stefan-Allen/CO550/tree/main/Stefan-Logbook/LogBook3(3)/Logbook%203%20(3))

![Screenshot1](https://github.com/Stefan-Allen/CO550/blob/main/Stefan-Logbook/Logbook3SS/Screenshot%202022-11-25%20164554%203%203%203.png)
![Screenshot3](https://github.com/Stefan-Allen/CO550/blob/main/Stefan-Logbook/Logbook3SS/Screenshot%202022-11-25%20164514%203%203%201.png)
![Screenshot2](https://github.com/Stefan-Allen/CO550/blob/main/Stefan-Logbook/Logbook3SS/Screenshot%202022-11-25%20164532%203%203%202.png)
![Screenshot4](https://github.com/Stefan-Allen/CO550/blob/main/Stefan-Logbook/Logbook3SS/2.png)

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

[LINK TO YOUR GITHUB CODE](https://github.com/Stefan-Allen/CO550/tree/main/Stefan-Logbook/LogBook3(4)/ContosoUniversity/ContosoUniversity)

![Screenshot1](https://github.com/Stefan-Allen/CO550/blob/main/Stefan-Logbook/Logbook3SS/Screenshot%202022-11-25%20165115%203%204%201.png)
![Screenshot3](https://github.com/Stefan-Allen/CO550/blob/main/Stefan-Logbook/Logbook3SS/Screenshot%202022-11-25%20165144%203%204%202.png)
![Screenshot2](https://github.com/Stefan-Allen/CO550/blob/main/Stefan-Logbook/Logbook3SS/Screenshot%202022-11-25%20165155%203%204%203.png)

## Question 5 (1 mark)

Explain one benefit of using the Entity Framework (EF) approach instead of direct database querying?

Entity Framework can be developed with not that much knowledge of a database as it does most of the operations and commands for you, 
Allows for easy control of data while direct database querying is much slower at importing data into memory.

## Question 6 (6 marks)

Research the following concepts and explain in your own words what they are and how they differ from each other 

- Database First - minimises the amount of redundant data while allowing you to control inconsistencies in the data, making sharing data easier while maintaining the security and database infrastructure. Database first approach uses entity framework which creates the class needed that's used as the link between the database and controller.

- Model First - Starts by creating the models and then based on the object models design the database models, this is mainly used in projects where the database isn't created yet it allows you to see the relations amongst all the models and entities while the database isn't made.

- Code First - Coding first focuses on what the client is after and building a system around that this can be one of the best models to use as its faster than the other approaches and focuses on the main goal while not having to worry about any of the databases while coding the project.

(Reference: https://msdn.microsoft.com/en-us/library/ms178359.aspx#dbfmfcf)

## Question 7 (2 mark): 

Which of the approaches in question 3 are we using in the ASP.NET Razor Pages tutorial (from Task 1)?

Model First