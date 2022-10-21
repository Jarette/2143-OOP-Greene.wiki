## Virtual Keyword

This virtual keyword is used to tell the compiler that a function in a 
base class can be overwritten by a function in a derived class. The 
virtual is only neccesary if the class calling the function is created
as a pointer  

### example of virtual keyword 

```
class Base {
public:
   virtual void print() {
    // code
    }
};
class Derived : public Base {
public:
    void print() {
    // code
    }
};
int main() {

    Derived derived1;
    Base* base1 = &derived1;

    // calls function of Base class

    base1->print();
    return 0; 
}
```