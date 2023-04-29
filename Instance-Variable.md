# Instance Variable

### Definition:
Instance variables are similar to class variables, with the major difference being that instance variables are declared and defined separately per instantiation.

For example, with our class variables, although they could be changed separately based on the instance, they were always declared at the same time and with the same values upon each instantiation.

Instance variables are declared but not defined until given a unique set of data.

### Example:
It's kind of confusing so let's jump into an example. Let's create a class with a blatant class variable and instance variable. We've used instance variables in almost every class example posted here but we'll exaggerate the difference so it's easier to see.

![image](https://user-images.githubusercontent.com/25186303/235274332-39622690-e806-4cf8-845e-79441b214af8.png)

As you can see, the boolean is_cute is set for each instance as true upon creation, while the name and color attributes rely on user input for explicit definitions. It can be confusing but they are different!