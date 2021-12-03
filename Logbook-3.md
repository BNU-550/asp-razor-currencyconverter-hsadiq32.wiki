# ASP.Net Web Applications
## Task 1 (4 marks) Scaffolding
 
Research and explain what ASP.NET Scaffolding is and why it is useful

In ASP.NET Scaffolding is a great utility used to generate code for basic CRUD templates, tailored to the users inputted code. This is return creates a data-driven website template that can include entity page templates, field page templates and filter templates. This saves time by generating the basics for you, without the need to debug and develop the same implementation from scratch.

## Task 2 (8 marks) – Showing Related Data

### [Razor Pages Contoso Github Code](https://github.com/BNU-550/asp-razor-contoso-hsadiq32)

Complete Step 1-3 of the ASP.NET Core Razor Pages Movies tutorial here:

[Part 2, Razor Pages Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-5.0#overposting)     
[Part 2, MVC Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-5.0)

Modify the Student Details page so that it shows the student details together with their enrolled course details on the one page/view

![](https://github.com/BNU-550/asp-razor-contoso-hsadiq32/blob/main/Screenshots/Students%20-%20Razor%20Contoso%20Haroon%20-%20Personal%20-%20Microsoft%E2%80%8B%20Edge%2002_12_2021%2017_11_10.png)

## Task 3 (4 marks) Overposting

Explain what over posting is and how to protect against it.

Overposting is an attack that can expose and modify unintended models using HTML manipulation to forcefully model-bind properties which are supposed to be restricted. This is possible if the request has not been patched to make use of only the required models. To rectify this, the developer could use a “BindAttribute” on an action method to essentially whitelist the request, making the restricted models inaccessible, while this does work it does require the developer to set all properties needed to bind. Another way to combat Overposting is to use two different methods or use a base class, distancing restricting properties from being accessed.

## Task 4 (20 marks) – Sort, Filter, Paging and Group

### [Razor Pages Contoso Github Code](https://github.com/BNU-550/asp-razor-contoso-hsadiq32)

Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages)

Provide evidence for the following in the form of screenshots:

### Sorting students
#### Enrolment Date

![](https://github.com/BNU-550/asp-razor-contoso-hsadiq32/blob/main/Screenshots/Students%20-%20Razor%20Contoso%20Haroon%20-%20Personal%20-%20Microsoft%E2%80%8B%20Edge%2002_12_2021%2017_12_22.png)

#### Last Name (A-Z)

![](https://github.com/BNU-550/asp-razor-contoso-hsadiq32/blob/main/Screenshots/Students%20-%20Razor%20Contoso%20Haroon%20-%20Personal%20-%20Microsoft%E2%80%8B%20Edge%2002_12_2021%2017_12_13.png)

#### Last Name (Z-A)

![](https://github.com/BNU-550/asp-razor-contoso-hsadiq32/blob/main/Screenshots/Students%20-%20Razor%20Contoso%20Haroon%20-%20Personal%20-%20Microsoft%E2%80%8B%20Edge%2002_12_2021%2017_12_17.png)

### Searching or filtering students
![](https://github.com/BNU-550/asp-razor-contoso-hsadiq32/blob/main/Screenshots/Students%20-%20Razor%20Contoso%20Haroon%20-%20Personal%20-%20Microsoft%E2%80%8B%20Edge%2002_12_2021%2017_12_43.png)

### Paging the student results
![](https://github.com/BNU-550/asp-razor-contoso-hsadiq32/blob/main/Screenshots/Students%20-%20Razor%20Contoso%20Haroon%20-%20Personal%20-%20Microsoft%E2%80%8B%20Edge%2002_12_2021%2017_11_00.png)
### Student statistics page
![](https://github.com/BNU-550/asp-razor-contoso-hsadiq32/blob/main/Screenshots/Screenshots%2002_12_2021%2017_39_40.png)