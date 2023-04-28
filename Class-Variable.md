# Class Variable

### Definition:
A class variable is a variable that is shared by each instance of a class. It is similar to a [static](https://github.com/aelious/2143-OOP-Nagel/wiki/Static) variable except that they can be changed separately from each instance. Essentially, the variable is set upon the object creation but it is still uniquely owned by that instance of the class.

### Example:
Let's take a look at our cat example again. I've added a few more methods and a class variable. Every cat starts out cute!

![image](https://user-images.githubusercontent.com/25186303/235262143-29f5ba4a-b915-43da-8667-f6fada842145.png)

Let's create a cat! We'll call him Garfield.

![image](https://user-images.githubusercontent.com/25186303/235262468-a641510d-9078-4665-b981-e11021106746.png)

Let's see if he's cute!

![image](https://user-images.githubusercontent.com/25186303/235262568-c85eb489-bde4-4d79-ac4b-344d29711cde.png)

He's so cute! 🥺 

![image](https://user-images.githubusercontent.com/25186303/235262685-82717e18-a317-4b53-aa09-c5b5e27ed912.png)

Let's add another cat, the mighty Springy! Let's see if she's cute too.

![image](https://user-images.githubusercontent.com/25186303/235262889-307d5fb9-157b-4fca-90b7-e95febc827c2.png)

Of course she is.

![image](https://user-images.githubusercontent.com/25186303/235262914-c3020dbb-7364-4154-ba9a-17ae2155431a.png)

Oh no, Garfield has been a bad cat lately. He ate all the lasagna... That's not very cute >:-( Let's change his cute value and see if he's still cute.

![image](https://user-images.githubusercontent.com/25186303/235262953-db6b766f-8d92-4579-8ee4-d72044773e5e.png)

Not cute at all. >:-(

![image](https://user-images.githubusercontent.com/25186303/235263075-f153394a-3dc7-4356-9915-522c8e9c0583.png)

But wait, is Springy still cute???

![image](https://user-images.githubusercontent.com/25186303/235263098-add9f1b2-6565-4820-bec8-4bb982e3b3df.png)

Of course, she is.

![image](https://user-images.githubusercontent.com/25186303/235263127-fa032847-bdd3-4d11-ab25-842356857a6a.png)

As you can see, both cats have the is_cute boolean set to true upon creation, but changing the value of one cat's cute boolean does not affect the other instances of a cat.