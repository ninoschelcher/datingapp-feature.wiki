# Frontend A1 Assessment
# Progressive Enhancement 

"Progressive enhancement is a strategy for web design that emphasizes core web page content first. This strategy then progessively adds more nuanced and technically rigorous layers of presentation and features on top of the content as the end-user's browser/internet connection allow."

Its more about optimization and stability for different browsers, devices and preferences than about having the fastest framework that works perfect on chrome but doesnt work well on other browsers.

Progressive enhancement starts by building the basic features first and testing these across all browsers and devices and check if its a seamless experience to the users. If everything works you can work on the more complex features and do the same thing. This way you can literally progressively enhance your website.

### Progressive enhancement consist of 6 core principles:

- Basic **content** should be accessible to **all web browsers**
- Basic **functionality** should be accessible to **all web browsers**
- Sparse, semantic markup contains all content
- Enhanced layout is provided by externally linked CSS
- Enhanced behavior is provided by unobtrusive, externally linked JavaScript
- End-user web browser preferences are respected

### Pro's

- Easy to use for users and search engine crawlers.
- Forces you to initially plan your project as a functional system using only basic web technologies.
- Foundation to fall back to when project grows more complex.
- Easily maintainable.

### Con's

- You cant use complex front-end interfaces to build your project progressive enhancable.

***

## Scope
Scope is what determines the accessibility/visibility of variables. 

* Every Function creates a new scope
* Variables defined inside a function are not accessible from outside the function.

There a 3 different types of scopes in JavaScript:
* Global Scope
* Function / Local Scope
* Block Scope

### Global Scope 

A variable that is declared outside of a function, all scripts and functions on a webpage can access it.
```jsx
var greeting = 'Hello World!';
function greet() {
  console.log(greeting);
}
// Prints 'Hello World!'
greet();
```

### Function / Local Scope
When a variable is declared within a function it's connected to that function and therefor has a local scope. This means that these variables are only accessible within that function. This is why variables with the same name can be used in the same script aslong as they're defined in different functions.

```jsx
function greet() {
  var greeting = 'Hello World!';
  console.log(greeting);
}
// Prints 'Hello World!'
greet();
// Uncaught ReferenceError: greeting is not defined
console.log(greeting);
```

### Block Scope
A variable that is only accessable in a block statement. Examples are `for, if and while loops.`
```jsx
{
  let greeting = 'Hello World!';
  var lang = 'English';
  console.log(greeting); // Prints 'Hello World!'
}
// Prints 'English'
console.log(lang);
// Uncaught ReferenceError: greeting is not defined
console.log(greeting);
```


***

## Higher Order Functions

"Higher-Order function is a function that receives a function as an argument or returns the function as output." 

Taking an other function as an argument is often referred as a callback function, because it is called back by the higher-order function. This is a concept that Javascript uses a lot.

There are several different higher order functions that are built into Javascript, for example:

- map
- sort
- reduce
- filter
- forEach

### Example

```jsx
const double = n => n * 2

[1, 2, 3, 4].map(double) // [ 2, 4, 6, 8 ]
```

### How am i gonna use HOF for my feature?

Well, i have already been using forEach to load the user data into my ejs file. I'm not really sure if im gonna use other ones since i dont really know if i have to work with arrays for my project. 

***

## Looping

Looping is a concept used in Javascript to execute certain actions/statements repeatedly. There are a few loops that are used a lot in Javascript:

- For
- While
- Do While

Personally i only use For loops if i have to use them since thats just the first one i learned and is the easiest one for me to use. Maybe i will stumble upon a point where i have to use other loops.

### For Loop

A for loop is a loop used for repeating until a specific condition sends false back.

```jsx
let str = '';

for (let i = 0; i < 9; i++) {
  str = str + i;
}

console.log(str);
// expected output: "012345678"
```

### While Loop

A while statement executes its statements as long as a specified condition evaluates to true.

```jsx
var text = "";
var i = 0;
while (i < 10) {
  text += "<br>The number is " + i;
  i++;
}
//The number is 0
//The number is 1
//The number is 2
//The number is 3
//The number is 4
//The number is 5
//The number is 6
//The number is 7
//The number is 8
//The number is 9

```

### Do While Loop

The do...while statement repeats until a specified condition evaluates to false.

```jsx
var text = ""
var i = 0;

do {
  text += "<br>The number is " + i;
  i++;
}
while (i < 10);  
//The number is 0
//The number is 1
//The number is 2
//The number is 3
//The number is 4
//The number is 5
//The number is 6
//The number is 7
//The number is 8
//The number is 9
```

***

## Prototypes
_"Objects in JavaScript have an internal property known as prototype. It is simply a reference to another object and contains common attributes/properties across all instances of the object. An object’s prototype attribute specifies the object from which it inherits properties."_

### Example
![prototype](https://github.com/ninoschelcher/datingapp-feature/blob/master/wiki-images/prototypes.png)

### Constructors
_"The constructor method is a special method for creating and initializing an object created within a class."_

### Why should you use Prototypes?
When code gets more and more complex and you have to move more towards object oriented programming, Prototypes could come in handy to reduce complexity in code.

***

## Context
Context is always the value of the this keyword which is a reference to the object that “owns” the currently executing code or the function where it’s looked at.

```jsx
const User = function(firstname, lastname) {
  /* the 'this' refers to User */
  this.firstname = firstname;
  this.lastname = lastname;
  this.fullName = function() {
    alert( "My name is: " + this.firstname + this.lastname);
  };
};

let nino = new User("Nino", "Schelcher");
console.log(nino.firstname, nino.lastname, nino.fullName()); //"Nino", "Schelcher", "My name is Nino Schelcher"

```

Each function has it's own execution context (functional execution context). Just like closure, the functional execution context has all the access to the global execution context, but it's not the other way around. The global execution context doesn't have access to the functional one.


***

## Hoisting 

_"Conceptually, for example, a strict definition of hoisting suggests that variable and function declarations are physically moved to the top of your code, but this is not in fact what happens. Instead, the variable and function declarations are put into memory during the compile phase, but stay exactly where you typed them in your code."_

An important thing to know about Hoisting is that 2 Javascript phases happen when hoisting is happening in Javascript. These 2 phases are the Creation Phase and the Execution Phase, these 2 together are called the execution context.

### Creation Phase
In the creation phase the JS engine scans over the document to find functions for example, the engine compiles this code (it doesn't execute it _yet_). It also scans which variables or function are present in the document and stores the names of these variables. This is where the hoisting happens, since it only 'scans' the document, it puts all the variables at the top of the document so you can use variables and functions before the function is actually written out and executed.

```jsx
let firstName = "Nino" — undefined
let lastName = "Schelcher" — undefined

function getUserDetails() { — fn()
	console.log(firstName + lastName);
}

getUserDetails();
```

### Execution Phase
During the Execution Phase all variables gets the data that was stored in them assigned to it. From here on the code basically executes everything.

```jsx
let firstName = "Nino" — "Nino"
let lastName = "Schelcher" — "Schelcher"

function getUserDetails() { — fn()
	console.log(firstName + lastName);
}

getUserDetails();
```


***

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

Variables that are made and assigned in the global scope, can be accessed in a function.
### Resources:
- Cosset, D. (2019, 16 februari). Higher-order functions in Javascript. Geraadpleegd op 26 mei 2020, van [https://dev.to/damcosset/higher-order-functions-in-javascript-4j8b](https://dev.to/damcosset/higher-order-functions-in-javascript-4j8b)
- Loops and iteration. (2020, 30 januari). Geraadpleegd op 26 mei 2020, van [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration)
- JavaScript while Loop. (z.d.). Geraadpleegd op 21 juni 2020, van https://www.w3schools.com/Js/js_loop_while.asp
- Wikipedia contributors. (2020b, 5 mei). Progressive enhancement. Geraadpleegd op 7 mei 2020, van [https://en.wikipedia.org/wiki/Progressive_enhancement](https://en.wikipedia.org/wiki/Progressive_enhancement)
- Dwyer, S. (2009, 22 april). Progressive Enhancement: What It Is, And How To Use It? Geraadpleegd op 7 mei 2020, van [https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/](https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/)
- Dubey, P. (2018, 7 november). What is Progressive Enhancement, and why it matters. Geraadpleegd op 7 mei 2020, van [https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/](https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/)
- Progressive Enhancement - Seobility Wiki. (z.d.). Geraadpleegd op 7 mei 2020, van [https://www.seobility.net/en/wiki/Progressive_Enhancement](https://www.seobility.net/en/wiki/Progressive_Enhancement)
- Closures. (2020, 31 mei). Geraadpleegd op 11 juni 2020, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
- The many faces of “this” in Javascript. (2017, 6 oktober). Geraadpleegd op 17 juni 2020, van https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e#:%7E:text=Context%20in%20JavaScript%20is%20related,the%20function%20is%20executing%20in.&text=this%20is%20determined%20by%20how%20a%20function%20is%20invoked.
- This. (2020, 2 juni). Geraadpleegd op 17 juni 2020, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this
- Gupta, D. (2019, 6 januari). Understanding Javascript ‘this’ keyword (Context). Geraadpleegd op 21 juni 2020, van https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786
- Hoisting. (2020, 27 maart). Geraadpleegd op 11 juni 2020, van https://developer.mozilla.org/en-US/docs/Glossary/Hoisting
- Mishra, R. (2020, 20 april). Prototypes in JavaScript - Better Programming. Geraadpleegd op 11 juni 2020, van https://medium.com/better-programming/prototypes-in-javascript-5bba2990e04b