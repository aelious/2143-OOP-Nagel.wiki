# Friends

### Definition:
Friend can seem confusing, but it isn't! Picture this: I have a private collection of pokemon cards. I only share my pokemon card collection with my friends! And only I get to decide who is my friend!

Okay, it sounds silly but that is exactly what friend does. Friend is a keyword you can tack on before a separate class or function that essentially tells the class you're declaring it in that it is alright for the friend class/function to access the class's private data. It is seen often when overloading the ostream operator. The ostream operator typically wouldn't have access to a class's private data. But when you overwrite it and declare it a 'friend' to whatever class you want to print, it can access all of the data you want it to.

### Example:
I'll use a less silly example and show you an overloaded ostream example. First let's define our cat class.

![image](https://user-images.githubusercontent.com/25186303/235269796-35fea1fc-aea3-43a4-bcb2-e6a45350f613.png)

Now, if we want to print out a cat's data, we could write getters and setters... But what if we want to be able to just cout the info in a nicely structured way? We can do that! First declare the ostream operator a friend inside your class: 

![image](https://user-images.githubusercontent.com/25186303/235270231-5c281cad-b7d3-42e4-b6f5-4b9c463cb764.png)

Now you need to define what you want ostream to print when you attempt to print the class! This definition can be done inside the class in the declaration with the friend keyword, but it's typically done outside the class so let's do that!

![image](https://user-images.githubusercontent.com/25186303/235270498-3dab7cd2-e4e0-4614-b2b8-be0501c9916c.png)

Note that the function has no problem accessing a cat's name and color even though that data is usually private! It's great for structuring fast outputs!

We can put our newly overloaded function to use by creating our cat Springy and just printing her out!

![image](https://user-images.githubusercontent.com/25186303/235270425-aca2e7c7-b1f1-42db-b73b-fbf074d44274.png)

Which outputs: 

![image](https://user-images.githubusercontent.com/25186303/235270516-f0dfbf1d-0c20-4457-8b39-6c803665aea3.png)

The friend keyword is what allowed us to overload ostream in this way, as normally those data members cannot be accessed. You can overload ostream on normal variables with no problem, but when using it on a class with private data members to print, it must be declared a friend!

One downside to friend is that it absolutely breaks encapsulation as the friend function or class now has unfiltered access to every private data member its been declared a friend to. Use it wisely and sparingly!