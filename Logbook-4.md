# ASP.Net Software Tools

## Question 1 (12 marks) – Explain Git
1. What is it?
2. What is commit, push and pull
3. What is clone
4. What is branching
5. What is a pull request
6. What is an Issue

***


1.) Git is a software application built for tracking changes among files in a specific directory which is commonly used for pipelining work across programmers working together developing source code. This allows developers to keep track of changes and have control over them structurally in a more systematic way. It was originally created in 2005 by Linus Torvalds for the development of the Linux Kernel.

2.) Commit – In Git the command “commit” records changes to the repository which were made locally on the developer's hardware. Therefore, changes were made and Git is told to register them, this is accommodated with a comment and optional description, making changes more distinguishable.

Push – When you “push” in Git local repository references which were updated from using the “commit” command are synced/uploaded to the remote repository online along with the changed files becoming the latest snapshot, therefore pushing updates that have been made.

Pull – In Git the command “pull” works fundamentally in the same way as push does but goes the other way around. The Git remote repository uses its latest snapshot (repository references and data content) to be downloaded by the local Git client to allocate files that need to be downloaded/modified locally, all in all to sync the remote and local repository.

3.) In Git “clone” is a command used to create a local repository that is identical to its remote repository, this allows the user to make all edits locally rather than over an online connection which is slower and less reliable.

4.) In Git “branch” is a command that creates an independent line of development, which allows the developer to implement new features without disrupting its main branch of code, serving as an abstraction for editing, staging, and committing. To do this, Git stores a branch as a reference to commit.

5.)  A “pull request” is a command used for a developer to alert the repository group members they have finished developing a feature, allowing the group to review, comment, modify and merge the given feature to the main branch.

6.) An “issue” in Git is used as a time-stamped flag to bring to light concerns or logic that doesn’t function properly, allowing the developer to keep track and cross-reference work efficiently, rectifying problems in a more organized manner.

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

Code minification is a process of reducing code and markup in scripts and web page code. By doing this, websites can load much faster, needing a lower amount of data to be downloaded, done by removing redundant and unneeded code. Although, minification of code can make the source look much more unreadable as it removes user-readable layouts, making it harder to develop.

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

Bootstrap is a widely used CSS Framework, made for developing mobile-friendly and responsive websites. It is great for building web interfaces with its large range of CSS presets, which are modern and simplistic, catering for a wide range of web designs. This is all available by simply referencing given keywords in a HTML, therefore designing a webpage can be fast to develop and look appealing. The Bootstrap grid system uses a total of 12 columns where data inside rows will be spaced out responsive to the width of the webpage depending on the column size. These columns can be variable in size but must add up to 12 to make sure the content is composed properly onscreen.

## Question 4 (2 mark) – User Sign Up and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

It would not be advantageous to build my own user and login system from scratch within ASP.net as it would be very time consuming, can be very buggy and have potential security issues. While the default ASP.net login system is a tried and tested method which has been coded to a high standard from the get-go with an adequate level of security.

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

The question mark in the declaration indicated that the value used can be null, this means the id can be an integer or null without producing datatype error, In addition, this can also indicate to the Entity Framework to create a database which allows null values in that specific column.

## Question 6 (8 marks) – demonstrate your understanding of MVC

a. Explain the different roles of Models, Views, and Controllers in the MVC paradigm. 

b) Where should your business logic predominantly reside (Models, Views, or Controllers)?

c) Can you use C# code in your Views? (yes/no – and then explain)

d) Explain the MVVM design pattern used by Razor Pages

***


a) Models are seen as the central logical component of a web application, holding classes that dynamically holds the app data, rules, and logic. A Model can be seen in the form of the C# programming language.

Views are front-end code primarily designed for users to interact with the web application. Essentially providing a user interface for the model, allowing input and output. Views can use HTML, CSS, JavaScript, JSON, C# and more.

Controllers interact with both Views and Models. It responds to inputs, with optional validation, to then be converted to commands which can go to both Views and Models. A Controller can be seen in the form of the C# programming language.

b) With business logic handling the transfer of data between the user interface and database, the most suitable place for the latter would be as a Model. This is because the business logic should have no direct interaction with the user interface - only the application data, meaning the Views and Controllers are redundant for this task.

c) You can use C# in your Views although an @ symbol is required at the beginning of the code to notify where C# code is used. Properly formatted braces are then used to signify the end of the C# code and the transition back to standard web HTML code.

d) The MVVM design pattern used by Razor Pages is a structural design pattern containing three architectural components (Model, View, Model View), each having different uses.
Models control business logic and data, lacking a user interface, making it the front-end of the web application.
Views compose of the layout and structure of the user interface, moulded around the model’s logic and data, making it the front-end of the web application.
Model Views effectively binds properties of both the model and view making it the middle-tier in the web application.