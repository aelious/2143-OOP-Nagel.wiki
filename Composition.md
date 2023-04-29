# Composition

### Definition:
Drum roll for composition please. It's one of the coolest features in programming. So far we've learned that classes have attributes and methods. But they may also have attributes that are instances of other classes! 

Composition represents the "has-a" relationship. 

Let's start at the ground and work our way up. Think of a heart. A heart has many different functions, such as pumping blood and... some other stuff (look I'm a CS major not a premed student). A heart can be considered its own class based on its unique functionality. In having a class unique to something like a heart, we allow for other classes to absorb their unique functionality. For example, a human class can create an instance of a heart on its instantiation. And a cat class can also create an instance of a heart upon its instantiation. 

### Example:
We'll use the heart example to keep things rolling. Let's start with creating a heart class:

![image](https://user-images.githubusercontent.com/25186303/235265108-3b2d610b-63ba-423b-a56c-eb3bdac764f6.png)

Here we'll create a new cat class and it will be composed of a heart instance!

![image](https://user-images.githubusercontent.com/25186303/235265284-1d763f90-e99f-416e-bb10-c436e95ee6ca.png)

Notice now, that when we make an instance of a cat, an instance of a heart is created (as seen through the message via the constructor).

![image](https://user-images.githubusercontent.com/25186303/235265408-a585d430-1501-4ca4-9944-c42a0255c5ad.png)

Leads to:

![image](https://user-images.githubusercontent.com/25186303/235265393-e69d0480-3f44-4dc4-847f-a719904df4ae.png)

We can access the object's attributes using dot notation.

![image](https://user-images.githubusercontent.com/25186303/235265681-e799dd9f-c0db-437d-bb03-463aebd07f8d.png)

Leads to:

![image](https://user-images.githubusercontent.com/25186303/235265703-14e5a19f-6f40-4148-8c65-351ee634ce91.png)

Composition has many great uses. It's more popular than inheritance as most interactions will represent a "has-a" versus an "is-a" relationship.
It's just really freaking cool.