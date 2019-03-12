## Concept
### PAF
Partially applied function is an expression that a function call without all arguments provided.
```
def sum(a:Int,b:Int,c:Int):Int = a + b + c
val add3 = sum(1,2,_:Int)
// add3 is a PAF
```
### Repeated Parameters
```
def echo(a:String*) = for( arg <- a) println(arg)
echo(Array("a","b","c"))
```

### High Order Functions
Functions that take function as parameter or return functions

### Curried Functions
Curried functions are functions with more than one parameter list

## Call-by-name
A function that accepts an expression that is not evaluated until it's called within a function




