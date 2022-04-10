# Models
  
In the web application, there are 4 models which are Courses.cs, Modules.cs, Students.cs and StudentsModulesViewModules.cs.

### Courses.cs

This class is for the courses attributes to be held such as CourseID, CourseFee and CourseName. The class has one public class method which contains the 3 attributes. CourseID is an public virtual and is an get and set. The CourseFee is an public virtual int which is also a get and set. And finally the CourseName is an public virtual string and is also an get and set.

### Modules.cs

This class is the attributes created for the module controller class which we will later discuss about. This class contains 7 variables within one public method. The attributes consist of ModuleID, CourseID, ModuleCode, ModuleTitle, StartDate, EndDate and Courses. The ModuleID has an data variable of public virtual int and is a get and set. The CourseID has a public virtual int as it's data variable and it being an get and set. The ModuleTitle is an public virtual string which is a get and set. The StartDate is a public virtual DateTime which is a get and set. The EndDate is a public virtual string data variable with is being a get and set. And the Courses is a public virtual courses data variable, the reason why it's courses due to it being foreign key to the courses class. 