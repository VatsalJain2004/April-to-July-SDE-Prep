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

### Hoisting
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

    var myName = getName();
  ```