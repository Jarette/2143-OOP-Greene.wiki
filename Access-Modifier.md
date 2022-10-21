## Access Modifiers

Access modifiers are key words used when creatng a class that restrict the
access of certian pieces of data for different objects or other classes 
that might be derived from this class. These access modifiers are:

### Private

Private restricts access of data to only methods or functions that are 
found within the class itself. So objects and outside functions would not 
be able change an of the data located under this heading.

### Protected

Protected is similar to private but allows access to classes that are derived from the original class but not objects that are created from 
the class

### Public 

The public key word allows for classes, subclasses and objects that 
created using the class to get access to any attributes and methods that 
were under this heading.

### example of use of access modifiers

```
myclass{
private:
    string address
    int SSN
Protected:
    string name
Public:
    string getname();
}
```