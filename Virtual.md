# Virtual

### Definition:
The virtual keyword is a function modifier in c++. It is most often used when you are creating an instance of a sub class and using a pointer or reference to point at that subclass. Virtual signals to the compiler that run-time polymorphism will be needed and it will wait for the appropriate information before compiling the code. 

Essentially a pointer to a sub class may erroneously call a super class's constructor if it is not explicitly overridden via the virtual keyword.

### Example:
Let's start with a class and sub class. We'll use Animal as our super class and Cat as our sub class.

![image](https://user-images.githubusercontent.com/25186303/235282281-cec902c1-96ec-4095-9369-ea0f8cfbc499.png)

We haven't implemented virtual yet. Let's see why it'd be necessary.

![image](https://user-images.githubusercontent.com/25186303/235282343-f9d52860-4315-4240-b58d-2ec38aad3075.png)

Here we create springy, an instance of Cat, and cat, a pointer to an Animal with springy as the address it's pointing to.

![image](https://user-images.githubusercontent.com/25186303/235282367-c656f82f-716e-4590-af7c-0a1fec9b3ac2.png)

Even though springy is a cat, the pointer to it calling makeSound() produces Animal's makeSound() method output instead of Cat's. We can fix this using the virutal keyword.

![image](https://user-images.githubusercontent.com/25186303/235282499-417ba1bf-c149-4fc5-acc1-b021c197dc59.png)

Note that the inclusion of the override keyword is not necessary but helpful for better understanding of the code. Now that we've changed our code to include virtual, let's run the program again!

![image](https://user-images.githubusercontent.com/25186303/235282525-22a65c60-6d34-4c3a-b925-0e2f4feab697.png)

Awesome! We were able to get 2 calls of Cat's method makeSound() instead of any using Animal's.

Virtual is useful only when using pointers or references to a sub class and does little else otherwise. It is useful in ensuring your code is using the correct methods though!