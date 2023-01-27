# Abstraction

### Definition:
Abstraction is the intentional obscuring of implementation details deemed nonessential for function to the basic user. For example, let's say you drive a car. You know what functions certain buttons and levers possess. Turning a specific lever flips on the turn indicator, another button controls the radio, etc. You may not have a clear understanding of how they actually function and work because it is generally nonessential for you to know, however you are still able to operate the car. The same is true in abstraction, a key concept in [objects](https://github.com/aelious/2143-OOP-Nagel/wiki/Object).

In code, this can include hiding attributes behind methods via [access modifiers](https://github.com/aelious/2143-OOP-Nagel/wiki/Public,-Private,-and-Protected) (See: [Encapsulation](https://github.com/aelious/2143-OOP-Nagel/wiki/Encapsulation)), layering access to sensitive methods, and extending classes through [inheritance](https://github.com/aelious/2143-OOP-Nagel/wiki/Inheritance).

### Example:
A code block to demonstrate abstraction can look as such:

![image](https://user-images.githubusercontent.com/25186303/215167924-beccbaf9-0ef8-4e5a-93a6-fd0233dbe26b.png)

Note that the properties onOrOff and channel are both private by default and therefore inaccessible by simply calling them. If we attempted to access these variables using direct member selection through dot notation, we would get an error.

![image](https://user-images.githubusercontent.com/25186303/215167444-18f34eec-2eec-49aa-9cc2-065e52fc4472.png)

However, we are able to manipulate the property values using our public methods.

![image](https://user-images.githubusercontent.com/25186303/215167701-1bbf5635-878c-4e65-80ae-86ec2691b3b1.png)

