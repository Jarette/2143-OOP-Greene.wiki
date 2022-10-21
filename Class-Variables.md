## Class variable

A class variable is a variable that is defined in a class and only a 
single instance of this variable is created no matter how many instances 
of the class is created. This is done by using the static keyword

### example of class variables:

```
class Myclass{
private:
    static int a = 0;
    int b; 

};
```