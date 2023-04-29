# Polymorphism

### Definition:
Polymorphism refers to the practice of overriding functions. This can be done during inheritance of traits that either don't fit the sub class quite right or can be expanded upon further for more precise usage pertaining to the sub class.

### Example:
Let's look back at our Human class and instead of using occupation as a sub class separator, let's use language instead. We'll start with our Human class.

![image](https://user-images.githubusercontent.com/25186303/235279673-a1a71c32-dc45-41b8-b8fc-ad659bbf7af6.png)

As you can see, the standard greeting for our default human is just a wave gesture. Let's create some sub classes that can speak a greeting instead.

![image](https://user-images.githubusercontent.com/25186303/235279828-7d5ee46e-ffd8-494a-a506-e7872f09e2dc.png)

Now when any of these sub classes is instantiated, it will have access to its class's unique greeting. Let's test it out.

![image](https://user-images.githubusercontent.com/25186303/235279873-d992f480-d58a-4cdf-a3e5-9032af8c0ab2.png)

Produces:

![image](https://user-images.githubusercontent.com/25186303/235279882-7d4c6083-c560-4b6b-af59-282dc6f15d87.png)

My terminal hates it, but as you can tell, they each have their own distinct greeting!