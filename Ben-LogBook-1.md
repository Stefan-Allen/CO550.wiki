# CO550 LogBook 1 (20%)

## Question 1 (12 marks) – Explain Git
1. What is it?
2. What is commit, push and pull
3. What is clone
4. What is branching
5. What is a pull request
6. What is an Issue

1 - Git is an open-source software that is used by developers for version control and distribution, through the use of repositories and branches, it is mainly used by developers to be able to work on source code at the same time with different versions and from different locations.

2 - A commit is when a git repository is updated with new file changes that were locally done, a push is when you push a newer version of the source code to the origin repository location, a pull is when you pull a newer version of the source from another repository location.

3 - A clone is when to make a copy of a branch of the repository, this is usually done so that the source code can be read or editted locally so that if there are an issues with the edits they do not affect the main version of the source code.

4 - Branching is a way of using version control by having multiple versions of the code that can have different edits, this can be useful when updating code as you can have a production branch that has the version that clients run and a development branch that the developers can work on without it affecting the clients experience.

5 - A pull request is a request for a branch to be pulled into another, this is done so that the edits can be checked to make sure that they will not break other parts of the code, it is also a way to stop developers editting branches that they shouldn't be editting.

6 - A git issue is a post of a bug or error with the code, these are helpful as they allow the developers to know that certin features are not working as intended, it also allows the developer to be able to make notes on the post so that other developers can see the information that has been collected on the issue.

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

Minification is the process of removing all whitespace and unnecessary characters to optimise the transportation and loading of the code, so that the website can load faster and use less data when downloading the webpage. The downside to minification is that it makes the code unreadable to the human eye, however this is not an issue as only the browser is required to read the code.

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

Bootstrap is an opensource framework used for front end web development, the libary is coded in HTML CSS and Javascript, it used for designing templates for navigation, forms, buttons and other interface components built into websites. Bootstrap is used for the development of web pages not web apps and is used to make it so that HTML elements such as colour, size and font all are the same on common components throughout the website.

Bootstap is also used for designing the layout of a webpage with the main component of the layout components being the Container as it tells everything else on the webpage how it should be placed and what size it should be, this is extremely useful as it allows web developers to size everything approriately all in one place which is alot easier than having to jump between pages to make sure they all have the sizes. 

## Question 4 (2 mark) – User Registration and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

It would not be advantageous due to the fact that it takes alot of time and testing to make a new system, you would then have the issue of making sure it is secure because you would not have the security updates that come with systems such as ASP.NET Identity that allowed for individual accounts and can be hosted using Microsoft Azure for easy access, systems like this allow for authietication to be made easier for developers since they don't have to create everything from scratch which could decrease the users experience or could have security flaws both of which would create issues for the company that would not happen when using a system such as ASP.NET Identity which already exists for this fuctionality.

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

The question mark means that the parameter is nullable, this means the provided value can be equal to null, if there was no question mark then the value would have to equal a number otherwise the program would throw an error, however as there is a question mark the value can be null, and no error would be thrown, this does mean that you have to make sure that the value is not null when working with it though.

## Question 6 (8 marks) – demonstrate your understanding of the following concepts

1. MVC design pattern and the different roles of Models, Views, and Controllers. 
2. Razor syntax, Using C# mixed with html in your Views/Pages?
3. The MVVM design pattern used by Razor Pages
4. Explain Dependancy Injection

MVC design pattern and the different roles of Models, Views, and Controllers -
MVC is a design pattern that consists of three different parts which are the Models, Views and Controllers.
The Model handles the data logic for everything, the View handles displaying the information in the model to the user and the Controller handles data flow into the Model instance/object and updates the view whenever data has changed that needs to be updated.

Razor syntax, Using C# mixed with html in your Views/Pages -
Razor syntax is a programming syntax used for embedding server based code in a web page it alsos for us to use C# in our webpage easily by intergrating code into the same file as our html code.

The MVVM design pattern used by Razor Pages -
The MVVM pattern is used when the presentation and model share the same layer, this is popilar in WPF and the main feature of MVVM is that the view is updated automatically when a chnage happens in the model which is very help for information and data handling as it requries less work from the developer.

Explain Dependancy Injection -
Dependancy Injection is a process of injecting the required classes into the class that depends on them, this is done with models in razor
