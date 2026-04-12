# JAVASCRIPT NOTES

## How does it work 
__Everything in Javascript happens in the Execution Context__

## Execution Context
| Memory Component (aka Variable Environment) | Code Component (aka Thread of Execution) |
| -------- | -------- |
| Varibales are defined here   | Each line is executed one by one   |
| Functions are defined here   | ------   |

- What is __<u>Thread of Execution</u>__  ?
  - A thread which executes each line (statement) one at a time (interpreter).
  
- **Javascript is a Synchronous Single Threaded Langauge** 
    - ### ***Question ---> Then why is js called async ? what is aj*ax** 


## What Happens when a js code is run ?
- Core Terminalogies - **Call Stack(Execution Context Stack, Program Stack, Control Stack, Runtime Stack, Machine Stack)**
- **Whenever a Function is Called (Function Invocation) a new Execution Contest, say EC, is created, inside the Global Execution Context**
- **What's this Stack ? This stack is used to manage all the EC's, and is the foundation of JS**
  - **How ? All variables, functions, are stored inside the main/global execution context & any fucntion inside creates another EX (which is then pushed into the EC Stack, already having the Global EC) inside of this GEC and also they are deleted (EC & evemn GEC) when their execution is completed, and also removed from the Stack, and when the complete JS code executed successfully, even the GEC gets popped from this Stack**

### ***Steps***
  - **A Gloabl Execution Context, say GEC is created**

  - Phase 1 - 

    - variable Encountered ? store inside its local (or GEC) and is initially assigned with value = **undefined** or a function is encountered ? then store its entire code block

  - Phase 2 - 

    - Code is Evaluated and fucntions and variables are now finally executed and computed.

## Hoisting
- ### How does Hoisting work ? It does use EC & GEC, defining vars as undefined.. but when executing how does it call the function if encountered, but for a variable only assign it as undefined ? and if that same function was like a arrow function / assigned to a variable.. then that variable will be undefined too..
```

  // firstName & secondName are undefined for the following case
    var firstName = function () {}
    var secondName = () => {}
  
    // but the function is itself called in the following 
    var myNameIs = getName();

    getName () {
        return "";
    } 
```
  
## <details>
<summary><b>Question/Answers & Hoisting Concepts for Let / var & const</b></summary>
  Good question — this is exactly where most people get confused.

  You’re thinking:

  “If `let` and `const` are hoisted… then why do they throw an error instead of giving `undefined` like `var`?”

  ### 🔥 The key idea:

  👉 **Hoisted ≠ Initialized**

  ---

  ### 🧠 What actually happens

  Even `let` and `const` **ARE hoisted**, but:

  * They are **created in memory**
  * BUT they are **NOT initialized**w
  * So they stay in something called the **Temporal Dead Zone (TDZ)**

  ---

  ### 📌 Example

  ```js
  console.log(a); // ❌ ReferenceError
  let a = 10;
  ```

  Why error?

  Because internally:

  ```js
  // Creation phase
  let a; // hoisted BUT NOT initialized

  // Execution phaseww
  console.log(a); // ❌ can't access before initialization
  a = 10;
  ```

  But this is NOT like `var`.

  ---

  ### ⚖️ Compare with `var`

  ```js
  console.log(x); // ✅ undefined
  var x = 5;
  ```

  Internally:

  ```js
  // Creation phase
  var x = undefined; // initialized

  // Execution phase
  console.log(x); // works
  x = 5;
  ```

  ---

  ### 💣 So why does `let/const` throw an error?

  Because JavaScript intentionally blocks access until initialization.

  This zone is called:

  ## 🚫 Temporal Dead Zone (TDZ)

  - ### The time between variable hoisting and initialization where accessing it throws an error. (this happens only for let & const based variables).

  ---

  ### 🎯 Simple analogy

  Think of variables like lockers:

  * `var` → locker is **open but empty** → you get `undefined`
  * `let/const` → locker exists but is **locked** → you get ❌ error

  ---

  ### ✅ Final takeaway

  * Yes, `let` and `const` are hoisted
  * But they are **not initialized**
  * Accessing them before initialization → ❌ **ReferenceError**
  * This behavior = **Temporal Dead Zone**

  ---

  If you want, I can show some tricky edge cases (like mixing functions + `var` + `let`) that really test this concept.</details>


### Whats the shortest js program ??
  - An empty js based file. Why ? because by default js provides us with ***"this"*** (aka ***window***) object in javascript & this might change for where it is used ?
- ## <details>
    You’re close, but that explanation needs a small correction.

    ### Shortest JavaScript program

    The shortest valid JavaScript program is simply:

    ```js
    ```

    *(an empty file)*

    ### Why this works

    JavaScript does **not require any code to be present**. An empty script is still a valid program because:

    * The JS engine parses it successfully
    * There are no syntax errors
    * It executes and immediately finishes

    ### About `this` and `window`

    This part of your reasoning isn’t quite accurate:

    * `this` is **not automatically “provided” as code**
    * It’s a **runtime binding**, not something that exists as a default statement
    * Its value depends on context:

    * In browsers (non-strict, global scope): `this === window`
    * In strict mode: `this === undefined`
    * In modules: `this === undefined`
    * In functions/objects: depends on how the function is called

    So the emptiness of the shortest JS program has **nothing to do with `this` or `window`**—it’s simply because JavaScript allows a program with zero statements.

    ### Even shorter?

    If you’re talking about **shortest *non-empty*** program, then something like:

    ```js
    0
    ```

    or

    ```js
    ;
    ```

    would count (both are valid and do essentially nothing).

    ---

    If you want, I can show you the shortest *useful* JS programs (like printing something or doing logic in minimum characters).
    </details>


## What is ***UNDEFINED*** ?
  - ### <details><summary>UNDEFINED VS NAN</summary>

    You’re mixing a few things here, so let’s untangle it cleanly.

    ### First: Is `undefined` a default for *everything*?

    Not exactly.

    * **Variables (declared but not assigned)** → `undefined`

    ```js
    let x;
    console.log(x); // undefined
    ```

    * **Object properties that don’t exist** → `undefined`

    ```js
    let obj = {};
    console.log(obj.a); // undefined
    ```

    * **Function parameters not passed** → `undefined`

    ```js
    function test(a) {
        console.log(a);
    }
    test(); // undefined
    ```

    But:

    * **Functions themselves are NOT excluded** — they are just values too:

    ```js
    let f;
    console.log(f); // undefined
    ```

    ---

    ### Second: Is `undefined` a keyword that *assigns* a default value?

    No — that’s not how it works.

    * `undefined` is a **primitive value**, not something that actively assigns itself.
    * The **JavaScript engine assigns it automatically** when something has no value.

    ---

    ### Third: Your math examples are flipped ❗

    You said:

    > `undefined + 5 = 5`
    > `NaN + 5 --> error`

    That’s actually incorrect.

    Correct behavior:

    ```js
    undefined + 5  // NaN
    NaN + 5        // NaN
    ```

    So:

    * `undefined` is **not safe for math**
    * It becomes `NaN` when used in numeric operations
    * `NaN` doesn’t throw an error — it just propagates

    ---

    ### Why does `NaN` exist then?

    `NaN` ("Not a Number") exists to **prevent crashes** and allow JS to continue running even when math fails.

    Example:

    ```js
    "hello" * 2   // NaN (not an error)
    ```

    ---

    ### Clean summary

    * `undefined` → means **"no value assigned"**
    * `NaN` → means **"invalid numeric result"**
    * Neither of them throws errors in normal arithmetic
    * JS prefers **silent failure over crashing**

    ---

    If you want, I can show you how JavaScript handles all weird edge cases like this — some of them are honestly mind-blowing 😄

</details>

## LEXICAL ENVIRONMENT
  - ### What is Lexical ? It is the location of that entry in a code base.
   
```js        
    function a () {
        b()
        function b () {
            console.log('This is some value')
        }
    }
    a() 
``` 
  - **Lexical Environment is the local memory + lexical environment of it parent**  
  - **So in essence (its like a node class in a linked list) where each lexical environment identifies itself & provides with information of its parent !** 
  - **Whenver a Execution Context is created.. each & every entry has a link (network / connection) to the lexical environment**


# Different Types of Errors
- ## Reference Error
  - ### When you've not declared a variable and are trying to access it.
```js
console.log(myName) // accessing a variable which is not yet defined or declared anywhere !
```

- ## Syntax Error 
  - ### When you've not declared a variable and are trying to access it.

```js
// Redeclaring a let / const variable again with same name is a perfect example of Syntax Error! As you try to initialize them or access it when it's not yet declared

// Example
let myName = "Vatsal Jain"
let myName = "Varun Jain"
```

```js
// Another example of Syntax Error is not abiding by rules for certain data --> Like not initializing value for a const type variable at the time of initialization 

const a;
// breaking the rule - that consty is defined 7 nredclared at the same time.
```


- ## Type Error
  - ### assigning a value of different type of a variable with fixxed type
```js
    const myName = "myName" // const is assigned a string value
    
    myName = 10; // this is a type error as you try to change type of a variable which has been fixed for it
```

# What is a Block ?
- ## Block also known as Compound Statement
- ## Syntax wise --> Block is just {} & anything (syntactically correct) is writen inside these curly braces, helping in grouping multiple statements as a single compound.
  - ## var based variables are available even outsideits scope
    - Scope ? Its the space (lines of code or lines or parts of code) between the {}


  - ### Shadowing --> V.Imp ==> bascially any variable only if is "var" will be shadowed by a var of same name in any scope & the scoped var can be overshadow (override or change / modify) the value for that variable.
    - ### To Summarize --> They share memory space, & hence  they dont become different and this is what happens for let & const --> they create separate instances despite same name, coz they dont share anny reference to each other & are separate existence in-itself.
    -  This Happens for every scope in js -->
```js
// for a function or a independent scope.. the above statement holds true but its a bit different & it is that a function creates a new Execution Context & hence things may differ there

var name = "User Name"
let age = 0
function getUserInfo () {
    var name = "Vatsal"
    let age = 21
    console.log($`My Name is {myName} & I am {age} old`)
}

// or 

{
    var name = "Varun"
    let age = 24
    console.log($`My Name is {myName} & I am {age} old`)
}
```

# Closure ? 
  - ## Clousure is a function bind together in its lexical environment

```js

// This is a simple closure Example
function x() {
  var a = 7;
  function y() {
    console.log(a);
  }
  y();
}

x();


// This is a the same Example but with a twist
function x() {
  var a = 7;
  function y() {
    console.log(a);
  }
  y();
}

x();
function x() {
  var a = 7;
    function y() {x  }
  return y();
}

// Logging the function itself
console.log(x);
// Output:
// ƒ x() {
//   var a = 7;
//   function y() {
//     console.log(a);
//   }
//   return y();
// }

// Calling the function
console.log(x());
// Output:
// 7
// undefined

// Assigning function reference (not calling it)
var clousevalue = x;

// Logging the reference
console.log(clousevalue);
// Output:
// ƒ x() {
//   var a = 7;
//   function y() {
//     console.log(a);
//   }
//   return y();
// }

// Calling and storing result
var closureValue1 = x();
// Output:
// 7

// Logging stored result
console.log(closureValue1);
// Output:
// undefined

// Error case
cl;
// Output:
// Uncaught ReferenceError: cl is not defined
``` 


# Function Statements A.K.A Function Declaration
```js
function func () {
    console.log('This is a Function Statement');
}
```

# Function Expressions
```js
var funcExpression = function func () {
    console.log('This is a Function Statement');
}
```

### Difference between function statement & expression is Hoisting --> Expression if called before declaration in function way returns a typeerror as it is defined as undefined initially

# Anonymous Function
```js
function () {} // This is wrong, but anonymous function are these only, its that the anonymouss functions have no identity of their own & hence & also they are used to assign values to other variables

const greet = function() {
  console.log("Hello!");
};

greet(); // Hello!
```


# Named Functions
```js
var namedFunctions = function namedFunctionExample() {} // This is named function, where you give name to the anonymous function.. and asign it to a variable


const greet = function getHello () {
  console.log("Hello!");
};

// getHello () // this would return a reference Error as it is not defined in the global context 
greet(); // Hello!
```

# Arguments & Parameters
```js
// params are paramters of a function --> identifiers for a function
function myFunction (param1) {
    console.log(param1)
}


// arguments are the real values assigned to params of its function when called!
myFunction ('This is an argument')
```

# First Class Functions
## The ability to use functions as values, return them as return_values, pass them to a function as arguments is what FIrst Class Functions mean!
```js
// 1. Assigning a function to a variable
const greet = function() {
  return "Hello!";
};

console.log(greet()); // Hello!

// 2. Passing a function as an argument
function sayHello() {
  console.log("Hello there!");
}

function execute(fn) {
  fn(); // calling the passed function
}

execute(sayHello);

// 3. Returning a function from another function 
function multiplier(factor) {
  return function(num) {
    return num * factor;
  };
}

const double = multiplier(2);
console.log(double(5)); // 10

// 4. Storing functions in data structures
const operations = [
  function(a, b) { return a + b; },
  function(a, b) { return a * b; }
];

console.log(operations[0](2, 3)); // 5
console.log(operations[1](2, 3)); // 6
``` 


# Arrow Functions 
- Part of ES6 (Ecma Script 6, 2015)


# CallBack Functions 
- ## Passing Functions as paramters to other functions, & letting the function decide when to use this fucntion, if it needs in any case

## ✅ One Line Summary
- ### First-class → feature of JS
- ### Anonymous → how a function is defined
- ### Callback → how a function is used

# EVENT LOOP DISCUSSION
- ## js is a Syncronous Single Threaded language
- ![alt text](event-loop-1.png)
  - ## Web Api's are part of the browser & not part of js!
```js
// but you use console.log to print even in normal environment (server-side-js) 
// Node.js is not just JavaScript — it’s:

// The V8 (executes JS)
// Plus a runtime layer written in C/C++

// That runtime layer creates global objects, including console.safe
```
- ![alt text](event-loop-2.png)

# JS ENGINE DISCUSSION
  - ## Takes js code --> parsing (parses it) --> compilation (compiles it) --> execution (executes it)      
  - ## Interpretter vs Compiler
    - ## JS is both, a interpretter and a compiler as it depends on the type of Engine js works on, & hence JiT came into role as well  
  - ## Js supports Just In Time (JIT) Compilation
  - Memory Heap --> Garbage Collector (done by Mark & Sweep Algorithm)