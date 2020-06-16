## Prototypes
_"Objects in JavaScript have an internal property known as prototype. It is simply a reference to another object and contains common attributes/properties across all instances of the object. An object’s prototype attribute specifies the object from which it inherits properties."_

### Example
![prototype](https://github.com/ninoschelcher/datingapp-feature/blob/master/wiki-images/prototypes.png)

### Constructors
_"The constructor method is a special method for creating and initializing an object created within a class."_

### Why should you use Prototypes?
When code gets more and more complex and you have to move more towards object oriented programming, Prototypes could come in handy to reduce complexity in code.


## Hoisting 

_"Conceptually, for example, a strict definition of hoisting suggests that variable and function declarations are physically moved to the top of your code, but this is not in fact what happens. Instead, the variable and function declarations are put into memory during the compile phase, but stay exactly where you typed them in your code."_

An important thing to know about Hoisting is that 2 Javascript phases happen when hoisting is happening in Javascript. These 2 phases are the Creation Phase and the Execution Phase, these 2 together are called the execution context.

### Creation Phase
In the creation phase the JS engine scans over the document to find functions for example, the engine compiles this code (it doesn't execute it _yet_). It also scans which variables or function are present in the document and stores the names of these variables. This is where the hoisting happens, since it only 'scans' the document, it puts all the variables at the top of the document so you can use variables and functions before the function is actually written out and executed.

```
let firstName = "Nino" — undefined
let lastName = "Schelcher" — undefined

function getUserDetails() { — fn()
	console.log(firstName + lastName);
}

getUserDetails();
```

### Execution Phase
During the Execution Phase all variables gets the data that was stored in them assigned to it. From here on the code basically executes everything.

```
let firstName = "Nino" — "Nino"
let lastName = "Schelcher" — "Schelcher"

function getUserDetails() { — fn()
	console.log(firstName + lastName);
}

getUserDetails();
```


## Closures

_"A closure is the combination of a function bundled together (enclosed) with references to its surrounding state (the lexical environment). In other words, a closure gives you access to an outer function’s scope from an inner function. In JavaScript, closures are created every time a function is created, at function creation time."_

So what it basically means is that inner functions can access variables of its outer functions and NOT the other way around  

```jsx
// global scope
var henk1 = "henk1"
console.log(henk4) //error
function func1() {
//local scope
 var henk2 = "henk2"

  function func2() {
  //local scope
  var henk3 = "henk3"

    function func3() {
    //local scope
    var henk4 = "henk4"

    console.log(henk1) // henk1
    }
  }
}
```
## Resources:
- Closures. (2020, 31 mei). Geraadpleegd op 11 juni 2020, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
- Hoisting. (2020, 27 maart). Geraadpleegd op 11 juni 2020, van https://developer.mozilla.org/en-US/docs/Glossary/Hoisting
- Mishra, R. (2020, 20 april). Prototypes in JavaScript - Better Programming. Geraadpleegd op 11 juni 2020, van https://medium.com/better-programming/prototypes-in-javascript-5bba2990e04b