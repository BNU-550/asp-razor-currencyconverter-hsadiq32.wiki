# ASP.Net Web Applications

## Task 1 Razor Pages Movies (8 Marks)
### [Task 1 Razor Pages Movies Github Code](https://github.com/BNU-550/asp-razor-movies-hsadiq32)
Complete Step 1-3 of the ASP.NET Core Razor Pages Movies tutorial here:

[ASP.NET Core 5.0 Razor Pages Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/razor-pages/?view=aspnetcore-5.0)     
[GitHub Classroom Repository Link](https://classroom.github.com/a/Q4VLQ4bn)

Provide suitable evidence in the form of screenshots that you have:

### 1. Successfully created a Razor Pages App
![](https://github.com/BNU-550/asp-razor-movies-hsadiq32/blob/main/Screenshots/Home%20page%20-%20RazorPagesMovie%20-%20Personal%20-%20Microsoft%E2%80%8B%20Edge%2025_10_2021%2020_37_11.png)
### 2. Added a model
![](https://github.com/BNU-550/asp-razor-movies-hsadiq32/blob/main/Screenshots/Screenshot%202021-10-25%20203946.png)
### 3. Scaffolded the model 
![](https://github.com/BNU-550/asp-razor-movies-hsadiq32/blob/main/Screenshots/Screenshot%202021-10-25%20204017.png)
### 4. Added your 3 favourite movies
![](https://github.com/BNU-550/asp-razor-movies-hsadiq32/blob/main/Screenshots/Home%20page%20-%20RazorPagesMovie%20-%20Personal%20-%20Microsoft%E2%80%8B%20Edge%2025_10_2021%2020_37_46.png)
![](https://github.com/BNU-550/asp-razor-movies-hsadiq32/blob/main/Screenshots/Home%20page%20-%20RazorPagesMovie%20-%20Personal%20-%20Microsoft%E2%80%8B%20Edge%2025_10_2021%2020_37_15.png)
 
## Task 2 MVC Movies (8 Marks)
### [Task 2 MVC Pages Movies Github Code](https://github.com/BNU-550/asp-mvc-movies-hsadiq32)

Complete Step 1-2 of the ASP.NET Core MVC Movies tutorial here:

[ASP.NET Core 5.0 MVC Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/first-mvc-app/start-mvc?view=aspnetcore-5.0&tabs=visual-studio)     
[GitHub Classroom Repository Link](https://classroom.github.com/a/XsXjq5mZ)

Provide suitable evidence in the form of screenshots that you have:
### 1. Created an MVC App
![](https://github.com/BNU-550/asp-mvc-movies-hsadiq32/blob/main/Screenshots/Home%20Page%20-%20MVC_Movies%20-%20Personal%20-%20Microsoft%E2%80%8B%20Edge%2026_10_2021%2013_48_05.png)
### 2. Added and model
![](https://github.com/BNU-550/asp-mvc-movies-hsadiq32/blob/main/Screenshots/Screenshot%202021-10-26%20154045.png)
### 3. Scaffolded a model
![](https://github.com/BNU-550/asp-mvc-movies-hsadiq32/blob/main/Screenshots/Screenshot%202021-10-26%20154152.png)
### 4. Added your three favourite movies
![](https://github.com/BNU-550/asp-mvc-movies-hsadiq32/blob/main/Screenshots/Home%20Page%20-%20MVC_Movies%20-%20Personal%20-%20Microsoft%E2%80%8B%20Edge%2026_10_2021%2013_48_20.png)
![](https://github.com/BNU-550/asp-mvc-movies-hsadiq32/blob/main/Screenshots/Home%20Page%20-%20MVC_Movies%20-%20Personal%20-%20Microsoft%E2%80%8B%20Edge%2026_10_2021%2013_48_09.png)

## Task 3 Razor Pages Contoso (10 marks)
### [Task 3 Razor Pages Contoso Github Code](https://github.com/BNU-550/asp-razor-contoso-hsadiq32)

Provide suitable evidence in the form of screenshots that you have:
### 5. Successfully setup the ASP.NET core web app
![](https://github.com/BNU-550/asp-razor-contoso-hsadiq32/blob/main/Screenshots/setup.png)
### 6. Configured a model
![](https://github.com/BNU-550/asp-razor-contoso-hsadiq32/blob/main/Screenshots/configured.PNG)
### 7. Scaffolded the model 
![](https://github.com/BNU-550/asp-razor-contoso-hsadiq32/blob/main/Screenshots/scaffold.PNG)
### 8. Initialised a database and seeded the database
![](https://github.com/BNU-550/asp-razor-contoso-hsadiq32/blob/main/Screenshots/initialised.png)

Screenshot your code and working UI where appropriate

## Task 4 MVC Contoso (10 marks)

### [Task 4 MVC Contoso Github Code](https://github.com/BNU-550/asp-mvc-contoso-hsadiq32)

Provide suitable evidence in the form of screenshots that you have:
### 5. Successfully setup the ASP.NET core web app
![](https://github.com/BNU-550/asp-mvc-contoso-hsadiq32/blob/main/Screenshots/setup.png)
### 6. Configured a model
![](https://github.com/BNU-550/asp-mvc-contoso-hsadiq32/blob/main/Screenshots/configured.PNG)
### 7. Scaffolded the model 
![](https://github.com/BNU-550/asp-mvc-contoso-hsadiq32/blob/main/Screenshots/scaffold.PNG)
### 8. Initialised a database and seeded the database
![](https://github.com/BNU-550/asp-mvc-contoso-hsadiq32/blob/main/Screenshots/initialised.png)

Screenshot your code and working UI where appropriate
## Question 5 (1 mark)

Explain one benefit of using the Entity Framework (EF) approach instead of direct database querying?

The Entity Framework fundamentally automates the process of direct database querying by mapping the user’s intended design, this could be mapped in the form of a database, domain classes or with a visual designer, then generating what is needed for these sections to communicate with each other. Therefore, connecting the database and code, making direct database querying consistent and easier to access with everything already synced.

## Question 6 (6 marks)

Research the following concepts and explain in your own words what they are and how they differ from each other 
- Database First
- Model First
- Code First

(Reference: https://msdn.microsoft.com/en-us/library/ms178359.aspx#dbfmfcf)

* Database First: The Database First approach can be used if the database is already designed and ready to be implemented. In this process, the database is analysed by the Entity Framework which then generates a visual design and domain classes, all orientated around the database. With this, the risk of data loss will be insignificant as any update or change will be directly executed on the given database. On the other hand, manually updating the database can become overwhelming with larger clusters of data to keep in sync with the program, therefore, having less control over the auto-generated Model Classes.

* Model First: The Model First method alleviates the problem of staying in control of the models with Database First, although it comes with its own set of problems. In this method, the user uses a Visual Designer powered with the Entity Framework to design models with set relations. The Entity Framework then generates a database and domain classes tailor-made for the model design, which is great when the data structure is big in size. As a by-product of this, whenever the database is modified, the model can be synced/updated without data loss. On the other hand, the visual diagram driven automated database scripts can cause data loss, where the only safe solution is to manually modify them, requiring a good understanding of SQL/database knowledge. This also means the user can’t have precise control model classes because the source code is auto-generated.

* Code First: The Code First approach is one of the most versatile methods using the Entity Framework. This method allows the user design the program using standard classes to define model objects, to then be used by the Entity Framework - this is without the need of any design tools or bloated autogenerated code outputted. Therefore, domain classes are used to generate databases using the Entity Framework, without producing visual designs this time around. This is great for small to medium-sized projects as it saves time. Although, good knowledge of object-relational mapping (ORM) is needed to maintain and modify the program which also means database management can cause data loss if not managed correctly.

## Question 7 (2 mark): 

Which of the approaches in question 3 are we using in the ASP.NET Razor Pages tutorial (from Task 1)?

In this scenario we are using the Code First approach as we are using standard classes to feed to the Entity Framework to create the database, with this, there is also no visual diagrams produced, solidifying the fact that the Code First method was used. This means the classes and database are synced with each other using data migration where the Entity Framework is called to keep everything consistent.

