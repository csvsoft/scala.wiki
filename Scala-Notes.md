## Concept

### Name Spaces
Scala has two namespaces:
 * values (fields, methods, packages and singleton objects)
 * types (classes and traits)

Java has four name spaces:
 * package
 * type
 * field
 * method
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

## Call-by-name/Call by value
call-by-name A function that accepts an expression /code block that is not evaluated until it's being used within a function
the parameter signature: =>
```
def showLong(t: => Long):Unit = println(t)
def showLongF(t: () => Long) :Unit = println(t)
showLong(123) // code bloc
showTime( {println("It is in a code block");123})
 showLongF( () => 123)  // You must pass in a function
```




