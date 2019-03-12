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

### Case Classes
Case classes add some syntactic sugar to a regular class:
* Factory method with same name as classes to create new instance of class without "new";
* Class parameters implicitly get prefixed with val, become field values.
* Compiler adds natural implementations for : equal, hashcode, tostring and copy.

### Pattern Match
Pattern match can be used to match
* Constant  case "Peter" => ....
* Type      case a:Int => ...
* Constructor  case User(firstName, Address(city,street)) =>  Most frequently used
* Sequence     case List(a,_*) => a // a is the first element
* Tuple        case (a,b,c) =>
Type eraser: generic type information is not available at the runtime.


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
### trait
In a trait , you can do anything you can do within a class except:
No class parameters


### Function literal / Anonymous Function
```scala
val add = (a:Int,b:Int) = a + b

```
### Partial Function
A partial function is a function that can not provide all the answer to all the values given in; A partial function has the type of PartialFunction[A, B](isDefinedAt, andThen, orElse)
```
def getSecondEle[T]:List[T] =>T = {
      case x :: y :: _ => y
    }
getSecondEle(List(1,2)) shouldBe(2)
assertThrows[MatchError] { getSecondEle(List(1)) }
```

## Scala hierarchy
Any (==,##, toString)
 * AnyVal -- Any primitives plus Unit
 * AnyRef -- Any reference classes ( eq/ne method is for Reference equality check)
   * Null   -- sub type of every reference classes
Nothing -- sub type of every other type






