The web application wiki page will be where the system analyst/coordinator will name all the classes that are under the model and controller folder, we will give a brief explanation of each class and name all the methods within them.

# Models
  
In the web application, there are 6 models which are Courses.cs, Modules.cs, Students.cs, StudentsModulesViewModules.cs, Modules1Controller.cs and ModuleDataInitaliser.cs.

### Courses.cs

This class is for the courses attributes to be held such as CourseID, CourseFee and CourseName. The class has one public class which contains the 3 attributes. CourseID is an public virtual and is an get and set property. The CourseFee is an public virtual int which is also a get and set property . And finally the CourseName is an public virtual string and is also an get and set property.

### Modules.cs

This class is the attributes created for the module controller class which we will later discuss about. This class contains 7 variables within multiple properties. The attributes consist of ModuleID, CourseID, ModuleCode, ModuleTitle, StartDate, EndDate and Courses. The ModuleID has an data variable of public virtual int and is a get and set. The CourseID has a public virtual int as it's data variable and it being an get and set. The ModuleTitle is an public virtual string which is a get and set. The StartDate is a public virtual DateTime which is a get and set. The EndDate is a public virtual string data variable with is being a get and set. And the Courses is a public virtual courses data variable, the reason why it's courses due to it being foreign key to the courses class. 

### Students.cs

This class has the attributes for the modules controller class. This class has 3 data variables within 3 properties which is called public class Students. Attributes names are Student ID which is an public integer, FirstName is a public string and finally the LastName is a also a public string. All the attributes are in a auto implemented property of gets and sets.


### StudentsModulesViewModels.cs

This class has 2 attributes of Modules and Students which are classes within the Models folder and they also references in this class. These attributes are in the public class named StudentsModulesViewModels. The attributes consist of Modules and Students and their properties are gets and sets. And also they are public. This class is made for the Modules controller and is a auto generated one.



### ModuleDataInitaliser.cs

This class is the data for the web application such as the models name, code and so on. This is a public class named ModuleDataInitaliser. This class has a protected override method named Seed with the context from the assignment2context class. The class has the courses and modules objects and attributes with the data added into the system e.g. CourseID, CourseName and so on.



### Modules1Controller.cs

This is the class made by the developer through the scaffolding and using entity framework. This class has multiple action result methods but different such as a Add, create, Delete , Index and delete confirmed. The public class is linked to the controller as it has code for the controllers. 


# Controllers

In the web application, their are 4 controller classes which are HomeController.cs, ModulesController.cs, Courses1Controller.cs and CoursesController.cs.


### HomeController.cs

This controller is for the homepage for the web application. The public class has three methods, the first method is called public Action Result Index. The action result is the return type for the controller method which is very key for the cod to actually work, within this method is a return view. The other method has About instead of the index, this will be where the message will be when viewing the application. Inside the code, there is a view bag message saying "Your application description page". The final method has Contact near the public ActionResult, and there is also a view bag message which says "The contact page". This message will be for when someone selects on contact page in the web application. 


### ModulesController.cs

This is the module controller where the module details will be such as variables, data types and so on. The first method will be the Modules detail, there is a private list in the first line of code to allow the developer to add objects for the modules. There's the attributes such as ModuleCode, ModuleTitle, StartDate and EndDate. They have their data types which are strings for module code and title, and new DateTime for start data and end date. With the data types there is a example of the information that can be written for each attribute such as (2022,2,11).


### Courses1Controller.cs

This class is was created through the scaffolding section with the entity framework, this class has the methods and function as CoursesController.cs.


### CoursesController.cs

This class is the controller for the course section of the web application, this class is contains methods for the course. This class allows the course area of the web application to work as it contains Find, details, create, Index, edit and delete which have action result methods within them. This class also has a public override void dispose method which released any unmanaged resources from the web application. Their is a action result delete confirmed method which confirms anything deleted and then send them to the index section.  







