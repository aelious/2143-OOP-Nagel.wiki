# Public, Private, and Protected
Public, private, and protected are all access modifiers for classes! By default in c++, a class's data members are private.

### Definitions:

#### **Public**: 
Allows for anyone inside or outside the class to access any data members with the public access modifier.

#### **Private**: 
Only allows access to data members by methods inside the class, friend functions, or sub classes that inherit private data.

#### **Protected**: 
Only allows access to data members by methods inside the class and sub classes. (Does not need to be explicitly inherited by sub classes)

### Example:

#### Public:
Let's create a class to help us understand the 3 access modifiers. We'll start off with **public** since it's the easiest to understand.

![image](https://user-images.githubusercontent.com/25186303/235280301-3adc20e9-4ef1-4386-b097-6f6a98332b0e.png)

In our animal class, we changed the default "private" access modifier to public. Because of this, we can now freely access an animal instance's data members from anywhere in the program.

![image](https://user-images.githubusercontent.com/25186303/235280331-d59feb5e-0903-4e35-89ad-099fb7fd396a.png)

Notice that this produces no errors since the data members are public.

#### Private:
Let's move onto the **private** access modifier. We'll rewrite our code to leave the attributes private.

![image](https://user-images.githubusercontent.com/25186303/235280409-6b6d3f28-a56a-4f3d-bb7f-68c2ed129e15.png)

In changing this, we can see that our program is no longer alright with us directly accessing Springy's data.

![image](https://user-images.githubusercontent.com/25186303/235280433-5bd21509-e0e0-4884-9cdb-6d27d3cc3c9e.png)

We would need to write getters and setters to interact with these attributes now.

#### Protected:
Private and public are pretty simple. Let's move onto the **protected** keyword. Protected is specifically used in inheritance, so let's rewrite our animal class as a super class for a sub class called Cat.

![image](https://user-images.githubusercontent.com/25186303/235280553-b8e028ea-d45c-458e-a984-ba9c704faaf3.png)

This looks fine and dandy, but if we wrote a method inside Cat to describe our cat we would be unable to access its name. This is because we only inherited the public data members of Animal, and name is private.

![image](https://user-images.githubusercontent.com/25186303/235280595-d0192e1c-374e-4fe5-9d45-a8243152371b.png)

To fix this, we can change the access modifier for name inside Animal to **protected**. This will allow our sub class to access it.

![image](https://user-images.githubusercontent.com/25186303/235280633-b965caa9-5a01-4ded-8d3e-230defd038ef.png)

And immediately, we can see that the error is lifted as Cat now has access to the name in its super class:

![image](https://user-images.githubusercontent.com/25186303/235280638-b97eed2c-252e-43a6-87ee-1c2064186155.png)

Let's try out our code:

![image](https://user-images.githubusercontent.com/25186303/235280667-0ec814f5-2653-4d1a-99ae-2bb73927f543.png)

Yields no errors and produces:

![image](https://user-images.githubusercontent.com/25186303/235280707-1a1f61bd-275c-4d81-95fb-a7a6c2ac223c.png)

