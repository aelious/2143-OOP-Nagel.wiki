# Inheritance

### Definition:
Inheritance represents the "is-a" relationship. Depending on how you are structuring a program, inheritance might look pretty different. But let's say we were making a program that used occupations as a same-level class separator! A doctor and a firefighter have a very obvious feature that they both share. They are both humans! They both have all of the functionality of a human plus some additional functionality based on their unique skill set.

It's awesome in coding, but since few things will share a relationship like this, it is used very sparingly and based on necessity.

### Example:
So what can inheritance do? Well let's try it out. We'll use our example from above with some pretty barebones but unique classes! First let's create a human class!

![image](https://user-images.githubusercontent.com/25186303/235272531-5ac9d882-04fe-409b-8f5a-0cef371c4d77.png)

Okay, so it's pretty basic. Our human has a name and an age, both with getters, and can eat, sleep, and breathe... It's fine for a simple example! Now let's create our doctor and firefighter and give them some unique functionality. 

![image](https://user-images.githubusercontent.com/25186303/235272651-6ab8968a-483d-4ab3-8e6a-6611b2fd72d0.png)

Again, not very robust, but we can see that Doctor has a unique property of specialty while FireFighter has a unique property of rank. Let's try creating one of each and printing them out.

![image](https://user-images.githubusercontent.com/25186303/235272441-b0a8c9bc-fcaf-4fbc-bb04-1f918ef2bb35.png)

Which produces:

![image](https://user-images.githubusercontent.com/25186303/235272494-b18a49f6-d171-4d0e-9ca4-a6c671e399ab.png)

With inheritance, both the doctor and the firefighter can do everything a human can do! Let's try it out.

![image](https://user-images.githubusercontent.com/25186303/235272681-59e32d6b-6262-4473-a49d-ea98c46970f4.png)

Produces:

![image](https://user-images.githubusercontent.com/25186303/235272691-7a9802f2-857e-4ccd-ac89-53ec7893ca91.png)

And that's inheritance! It looks different in different languages, but c++ allows you to choose which parts of a class you are inheriting. In this example, our sub classes (Doctor and FireFighter) inherited the public parts of Human. Since Human's public constructor set name and age, it had pseudo access to those members as well. Using getters we were able to retrieve the values that we set for those variables. Inheritance is very powerful but can be tricky to design properly. 