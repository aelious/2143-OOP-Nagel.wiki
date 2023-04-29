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
Let's create a class to help us understand the 3 access modifiers. We'll start off with **public** since it's the easiest to understand.
