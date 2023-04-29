# Constructor

### Definition:
We've briefly touched on constructors already, but let's dive into them further! 

A constructor is the method that is called upon creation of an object. It takes many different forms in programming, but regardless of the appearance or syntax, the functionality is shared across all languages. It's setting the base for your object. You can pass in arguments to an explicitly written constructor and it will take those arguments into account during the creation of your object. This could look like setting a character's name or ensuring that a piece of equipment is turned off upon instantiation. 

You can also overload constructors. This allows for classes to be more flexible in what they can receive to create your object. An overloaded constructor may take different types of parameters or a different amount of parameters. Constructors are also shared between inherited classes in some languages (not directly in c++). 

Classes also have default constructors that are built into the language. You don't need to define a constructor, but if you want specific values to be passed, you should write what you want the class to do with them!

### Example:
Yes I'm using a cat as an example again. You make me write a primer for OOP, I'm going to have fun with it! >:-( Here's an example of a default constructor for our cat class:

![image](https://user-images.githubusercontent.com/25186303/235266863-2f5a5aba-a702-4d99-8366-143a596c00f7.png)

Here, we create an overloaded Cat constructor that will accept arguments to set the initial values of our attributes!

![image](https://user-images.githubusercontent.com/25186303/235267289-da12af93-07cb-484f-95e1-1aba4a530e63.png)

Here, we create 2 instances of our cat using both constructors! The compiler will determine which constructor to use based on argument types and the number of arguments passed.

![image](https://user-images.githubusercontent.com/25186303/235267500-31df044c-90e6-485b-8a12-26674344a448.png)

Note that the object bob would not have any of its attributes set as nothing was provided for the constructor. And since the attributes are private and there are no getters/setters, this instance wouldn't be capable of much. But it's funny I guess.


