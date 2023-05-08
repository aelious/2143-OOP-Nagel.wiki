# Static

### Definition:
The static keyword is used to declare class variables and methods that are meant to be the same in each instance of a class. When one instance changes the variable's value, each instance of that class will have access to the updated value. Static variables and methods are stored in heap memory whereas most normal, non-global variables are stored on the stack.

### Example:
Let's say you're a crazy cat lady. The doctor said you should start keeping track of how many cats you have as too many can be detrimental for your health. In code that could look something like this:

![image](https://user-images.githubusercontent.com/25186303/235281621-a805b01c-6015-4ed3-84c3-9230fe2674c9.png)

** Note: I know why that is now :-) It needs to be defined outside the class otherwise the system might try to overwrite it on each new instantiation. But thankfully, the compiler recognizes that that's a problem and doesn't let you do it!

Now let's make just a couple cats...

![image](https://user-images.githubusercontent.com/25186303/235281647-291c9ae7-39fe-4946-a0ef-3e24a9286f4d.png)

We can run countYourCats() on any of our Cat instances.

![image](https://user-images.githubusercontent.com/25186303/235281670-a8d4f711-acf9-4d13-9eb4-066695cb462e.png)

Produces:

![image](https://user-images.githubusercontent.com/25186303/235281685-e353711b-f0f4-4e2d-9438-1b7b1a23b61b.png)

Static can be used in many useful ways. The way we used it here was essentially to see how many instances of a cat we've made but static can also be used in methods and functions to keep track of how many times they have been run. It's a very useful keyword!
