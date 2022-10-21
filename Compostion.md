## Composition

Composition is similar to inheritance where it allows another class to 
use the attributes and methods of another class but achieves this 
differently. Composition is achieved by creating an instance of a class 
as an attribute of another class. 

### Example  of Composition
```
class A{
public:
    void print(){
        cout << "printed";
    }
    };
class B{
 private:
    A A1;
public:
    B(){
        A1.print();
    }
    };
    int main() {
    B B1;
}
```
Output
```
printed
```