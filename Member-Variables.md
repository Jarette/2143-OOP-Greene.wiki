## Member Varibles 

Member variables are similar to instance variables and in some languages 
are all the same. Member variables are variables that are associated with 
a specfic object and can be accessed by methods in the class. These 
variables can share names with methods.

```
class Myclass{
private:
    int a;
    int b;
public:
    int Add(){
        return a+b;
    }
};
```