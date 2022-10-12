# CO550 LogBook 1 (20%)

## Question 1 (12 marks) – Explain Git
1. What is it?
2. What is commit, push and pull
3. What is clone
4. What is branching
5. What is a pull request
6. What is an Issue

1- This is a version control system used to help a group work together on projects. <br />
2- Commits are like save points which you can add messages and go back to if you encounter a problem after. <br />
   Push is used to upload your local repository to a remote repository. <br />
   Pull is used to download a remote repository to update your local repository. <br />
3- Clone is used to make a copy of a repository and is useful for when you want to have it on more than one device. <br />
4- Every time a commit is made a new branch is created. Branches are a way of seeing all of the changes and features added as you went along. <br />
5- A pull request lets others know that you made changes so they can update their repositories with what you have added. <br />
6- Issues are used to keep track of things like bugs.

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

Minification is used to remove all unnecessary characters like spaces from the source code in markup language to reduce the size of it.
By doing this it speeds up download time and saves storage space. This improves the efficiency as it takes less long to load and requires less bandwidth.

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

Bootstrap is an open-source CSS framework which is used for websites.
Tt useful as it has built in templates for navigation, forms, buttons and other interface components.
It is good for web interface layouts as it has a base code gives which means you don't have to start from scratch.
This prevents repetition in code as well as giving responsive designs that can adapt to screen sizes which allows it to be used on multiple devices.
By doing this it allows the website to stay consistent and keep the layout looking clean and clear.

The bootstrap grid system is based on 12 columns.

## Question 4 (2 mark) – User Registration and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

It wouldn't be advantageous as it would be a very buggy being a newly built system. This would also take a lot longer to build as you would be building from scratch as well testing after as well. Using your own system would also come with security risks as well as an existing system would already have security updates to stop this problem.

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

The question mark means that it is nullable. These are instances of the system.
This means that the value can be 0.

## Question 6 (8 marks) – demonstrate your understanding of the following concepts

1. MVC design pattern and the different roles of Models, Views, and Controllers. 
2. Razor syntax, Using C# mixed with html in your Views/Pages?
3. The MVVM design pattern used by Razor Pages
4. Explain Dependancy Injection

1- MVC design pattern is a software used to create user interfaces but separates them into three different parts.
Model is used to manage the data, View is used in the user interface and are markup syntaxes and controllers are used to monitor requests made to make 
sure everything is running smoothly. <br />
2- Razor syntax is code that can be used to create dynamic content when the web page is being loaded. <br />
3- MVVM is a software design pattern that is made to separate program logic and user interface controls. It stands for Model-view-Viewmodel.
This has all the software that solutions that overcome all the drawbacks to MVC. <br />
4- In software engineering, dependency injection is a design pattern where an object or function receives other objects or functions that it depends on