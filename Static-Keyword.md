## Static Keyword

The static keyword caused what is created using it to be stored on the 
heap which means that it hold its values in memory until the program ends 
and even outside of itsscope similarly to declaring a global variable.The 
static keyword can be added to variable in functions, class objects,
member variables in class, and methds in class. 

### example of static keyword

```

void counter(){
    static int count=0;
    cout << count++;
     }
int main(){
    for(int i=0;i<5;i++){
        counter();
    }  
}

```
Output
```
0 1 2 3 4
```