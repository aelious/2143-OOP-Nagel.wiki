# Multiple Inheritance

### Definition:
Multiple inheritance is the practice of having one class inherit from two different super classes. That is, one class absorbs the functionality and properties of two separate, distinct classes.

### Example:
We can use D&D as an example of this. Let's think of a wizard. A wizard is both a character and a magic user. Let's start by creating our 2 base classes, a character and a magic user.

![image](https://user-images.githubusercontent.com/25186303/235277610-f37a3684-3e7f-48dc-9e8f-2f82fc2c6a21.png)

Nice, they are entirely separate with no overlap of functionality, let's create a wizard class that will inherit from both classes now!

![image](https://user-images.githubusercontent.com/25186303/235277652-b263081e-a448-48f2-ab6b-67400b3f4a2d.png)

It's pretty bare bones, but you get the idea. In a more robust design, you could include more unique spells specific to a wizard. Let's create a barbarian too! The barbarian is a melee style fighter, so let's create another class it will inherit from as well.

![image](https://user-images.githubusercontent.com/25186303/235277711-5f7ba412-dd04-42d8-8454-32560247e0c7.png)

Now let's instantiate these bad boys and see what we get!

![image](https://user-images.githubusercontent.com/25186303/235277751-41fba349-2fd1-4e3b-b034-06412570959e.png)

Produces: 

![image](https://user-images.githubusercontent.com/25186303/235277777-2af2dfa8-1bde-4aef-91a6-be483074aab2.png)
