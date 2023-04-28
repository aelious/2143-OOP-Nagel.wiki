# Encapsulation

### Definition:
We've looked at encapsulation in our [abstraction](https://github.com/aelious/2143-OOP-Nagel/wiki/Abstraction) page already, but let's get more in depth here.

Encapsulation is a way to restrict access to some data members in a class. Think back to the car example in the [abstraction](https://github.com/aelious/2143-OOP-Nagel/wiki/Abstraction) page. You don't need to know specifically what your car is doing, what sensors it's reading, what valves it's changing, etc. Some actions you take on the car may need access to that data, but you specifically don't. This is the same in programming, some methods that you call may need access to private data, but you wouldn't need direct access to those data members yourself. 

Encapsulation allows for the creation of read-only or write-only variables and excels in providing proper security for more sensitive data. 

### Example:
When we think of encapsulation, usually we think of getters and setters. These are methods that, you guessed it, "get" a variable's value and "set" a variable's value. Let's look at implementation of these methods!

![image](https://user-images.githubusercontent.com/25186303/235268716-8335e4f9-8fdc-4892-8088-9af482f549d7.png)

Note that, similar to our TV example, we cannot just directly access the private data.

![image](https://user-images.githubusercontent.com/25186303/235269042-f3685567-1776-44a4-bcf6-78d567624299.png)

However, in using our getter, we are able to retrieve the private data.

![image](https://user-images.githubusercontent.com/25186303/235269108-7d16fd6e-5f3b-4422-b9cc-35526e7afb34.png)

It works the same for the setter!

![image](https://user-images.githubusercontent.com/25186303/235269170-d545477c-004e-493e-9473-98f5e23c45e3.png)

Usually encapsulation is further shrouded, but this is just an example. In normal use cases, you'd probably be several layers down in security before you had access to a private data member. For instance, layered methods that call other methods that call other methods that call other methods that finally use some getter method's returned variable before returning a further abstracted data sample back through all the calls. This essentially works to hide what was used to reach the final conclusive data that reached you. It's pretty dang cool, but can get complicated fast.