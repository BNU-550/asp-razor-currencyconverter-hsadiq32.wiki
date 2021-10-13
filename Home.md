# ASP.NET Web Applications
Logbook 1 (Unit 2)


## Task 1 (4 marks)

Create a simple Razor Pages script which lets a user enter their name and email address into input fields, press a button, and then a message which displays their name should appear. See Unit 2 slides for the relevant walkthrough. 

Make sure that your form can only accept a valid email address, and displays a suitable error message if no name
is entered. 

[Task 1 Github Code](https://github.com/BNU-550/asp-razor-currencyconverter-hsadiq32/tree/master/Task%201%20-%20SimpleRazorPage)  

### Index page
![](https://github.com/BNU-550/asp-razor-currencyconverter-hsadiq32/blob/master/Screenshots/Task%201/Home%20page%20-%20Razor%20Currency%20Converter%20-%20Google%20Chrome%2013_10_2021%2015_26_05.png)

### Both text inputs require an input or the user will be notified to do so when submitting 
![](https://github.com/BNU-550/asp-razor-currencyconverter-hsadiq32/blob/master/Screenshots/Task%201/Home%20page%20-%20Razor%20Currency%20Converter%20-%20Google%20Chrome%2013_10_2021%2015_26_37.png)

### HTML requires a properly formatted email address
![](https://github.com/BNU-550/asp-razor-currencyconverter-hsadiq32/blob/master/Screenshots/Task%201/Home%20page%20-%20Razor%20Currency%20Converter%20-%20Google%20Chrome%2013_10_2021%2015_27_18.png)

### Homepage name changes to what was inputted and shows prompt upon success
![](https://github.com/BNU-550/asp-razor-currencyconverter-hsadiq32/blob/master/Screenshots/Task%201/Home%20page%20-%20Razor%20Currency%20Converter%20-%20Google%20Chrome%2013_10_2021%2015_29_06.png)

## Task 2 (4 marks)

Implement a simple currency convertor script using Razor Pages.  You may hard-code the exchange rate into the script. 

[Task 2 Github Code](https://github.com/BNU-550/asp-razor-currencyconverter-hsadiq32/tree/master/Task%202%20-%20RazorCurrencyConverter)

### Index Page
![](https://github.com/BNU-550/asp-razor-currencyconverter-hsadiq32/blob/master/Screenshots/Task%202/Home%20page%20-%20Razor%20Currency%20Converter%20-%20Google%20Chrome%2013_10_2021%2017_24_20.png)

### Both dropdown menus can be mix-matched with each other
![](https://github.com/BNU-550/asp-razor-currencyconverter-hsadiq32/blob/master/Screenshots/Task%202/Dropdown.png)

### Error message if both currencies are the same
![](https://github.com/BNU-550/asp-razor-currencyconverter-hsadiq32/blob/master/Screenshots/Task%202/Home%20page%20-%20Razor%20Currency%20Converter%20-%20Google%20Chrome%2013_10_2021%2017_25_55.png)

### Error message if amount entered is negative
![](https://github.com/BNU-550/asp-razor-currencyconverter-hsadiq32/blob/master/Screenshots/Task%202/Home%20page%20-%20Razor%20Currency%20Converter%20-%20Google%20Chrome%2013_10_2021%2017_26_38.png)

### HTML does not allow any letters to be submitted
![](https://github.com/BNU-550/asp-razor-currencyconverter-hsadiq32/blob/master/Screenshots/Task%202/Home%20page%20-%20Razor%20Currency%20Converter%20-%20Google%20Chrome%2013_10_2021%2017_26_10.png)

### All conversions work well
![](https://github.com/BNU-550/asp-razor-currencyconverter-hsadiq32/blob/master/Screenshots/Task%202/Home%20page%20-%20Razor%20Currency%20Converter%20-%20Google%20Chrome%2013_10_2021%2017_26_58.png)
![](https://github.com/BNU-550/asp-razor-currencyconverter-hsadiq32/blob/master/Screenshots/Task%202/Home%20page%20-%20Razor%20Currency%20Converter%20-%20Google%20Chrome%2013_10_2021%2017_27_15.png)
## Question 3 (2 marks)

**Explain the difference between client-side code and server-side code.**

Client-side code is utilised on the client's hardware/computer where data can be processed, stored and altered making the client side of the operation less dependant of external factors, like the server-side. With this the client-side code can modify and load page elements without having to contact the given server every time an action is executed by storing a local cache of what's needed and using varying scripts to run actions, thus reducing the bandwidth stress for the server and also making elements load much faster due to the resources cached and processed locally. With this, there are many programming languages which can process and execute data on the clients hardware/software such as:

 - Javascript
 - VBScript
 - HTML
 - CSS
 - AJAX

Server-side code is centralised to a specific address where clients can download and upload data, this could be downloading the contents of a webpage to uploading a HTML form with user information. With this input and output connection with the client, server-side code has the higher privilege of controlling how content is processed and displayed, with access to the full source code unlike the on a typical client-side computer. Therefore server-side code can: connect databases, create privileges for users, ban certain clients, adapt and update server contents accordingly and much more.

## Question 4 (2 marks)
**What is the purpose of a database in a web application?**

The purpose of a database in a web application is foremost allowing the client to access their customised data efficiently. This gives the user to modify client-side data within the web app providers set boundaries which can range from filtering information to processing data to produce a more accustomed experience to the user. The by-product of this is putting less strain on a connection with the server as less bandwidth would have to be communicated between peers also making the web app load faster due to the data being stored locally removing excessive ping from the server for data.

## Question 5 (4 marks)
**Discuss the differences and similarities between ASP.NET Web Forms and ASP.NET Core Razor pages and explain why Razor Pages is more appropriate for modern web application development compared to Web Forms (Include at least 2 references and write at least 200 words)**

ASP.NET Core Razor pages and ASP.NET WebForms are fundamentally based on the same framework, meaning the functionality and syntax of the code is easily interchangeable. Although ASP.NET Web Forms is now seen as outdated and harder to scale. This is due to the different implementations of how the code was used in conjunction with the HTML. WebForms used controllers and views, in which it was common for the controllers to be very large in size (Microsoft, 2021), further increasing the number of views and dependencies, all in all, combining everything into a functional package became time-consuming and difficult because of the Model, View, Controller workflow. The Engineering Manager at Facebook stated “MVC got really complicated really quickly,” (Abel, A, 2014), this is because of how MVC is forcefully structured, making developers fragment code to a point where it becomes too complex to alter. To combat this Razor pages removes the Model, View and Controller in preference of a more unified system, like one with fewer moving parts. Instead of the MVC approach, Razor Pages use a Page model which contains the same fundamentals but in one space that is linked to the target HTML, being simple in its nature, this allows the developer to scale and fine-tune code without having to go 3 separate stages. Therefore, Razor Pages helps to defragment the developer's code environment encourages a healthier scalable design while WebForms holds a structured platform from the start, which may be good for prototyping.

**References**

Abel,A Facebook: MVC Does Not Scale, Use Flux Instead (2014). Available at: https://www.infoq.com/news/2014/05/facebook-mvc-flux/

Microsoft (2021). Available at: https://docs.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/develop-asp-net-core-mvc-apps#why-razor-pages
