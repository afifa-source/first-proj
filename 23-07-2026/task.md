# Day 1 - JavaScript Fundamentals

## Topics Covered

- What is JavaScript?
- How JavaScript Works Under the Hood
- Execution Context
- Execution Stack (Call Stack)
- Event Loop


### What is Javascript?

 JavaScript is a programming language use to make web pages interactive. It helps us add features like button clicks, form validation, dynamic content and animations. JavaScript runs inside the browser and it can also run outside the browser by using Node.js.  also JavaScript files usually have the `.js` extension.

---

### How JavaScript Works Under the Hood
So JavaScript  work behind the scenes that user don't noramlly see in this way:
Before JavaScript executes the code, it first parses(analyze) it. Parsing means the JavaScript engine reads the code and checks if there are any syntax errors. If everything is correct it creates the required memory for variables and functions and then starts executing the code.

---

### Execution Context

 Execution Context is the environment where JavaScript executes code. Before running the code, JavaScript creates an execution context to store the variables, functions, and other information needed during execution.

There are two types of execution contexts:

1. Global Execution Context (GEC)

- It is created only once when the JavaScript program starts.
- It contains all the variables and functions declared outside any function.
- It remains active until the program finishes.

2. Function Execution Context (FEC)

- It is created every time a function is called.
- Each function gets its own execution context.
- After the function finishes executing, its execution context is removed.
## Example

let name = "Ali";

function greet() {
    console.log("Hello");
}

greet();
## What Happens?

- When the program starts, JavaScript creates the Global Execution Context.
- The variable `name` and the function `greet()` are stored in the Global Execution Context.
- When `greet()` is called, JavaScript creates a new Function Execution Context for it.
- After the function finishes, its execution context is removed.
- The Global Execution Context remains until the program ends.

### Execution Stack (Call Stack)

I learned that the Execution Stack also called the Call Stack keeps track of the functions that are currently being executed.

Whenever a function is called  JavaScript adds it to the top of the stack. If that function calls another function, the new function is also added to the top. After a function finishes its work it is removed from the stack.

The Call Stack follows the **LIFO (Last In, First Out)** principle  which means the last function added to the stack is the first one to finish.


### Event Loop
 JavaScript is a single-threaded language which means it can execute only one task at a time.
Some operations  such as `setTimeout()` and API requests, take time to complete. Instead of blocking the program JavaScript sends these tasks to the browsers Web APIs. Once they are completed they are placed in the Callback Queue.

The Event Loop continuously checks whether the Call Stack is empty. When the stack becomes empty,the Event Loop moves the next task from the Callback Queue to the Call Stack so it can be executed.

## Example

console.log("A");

setTimeout(() => {
    console.log("B");
}, 2000);

console.log("C");


Output

A
C
B


#### Explanation

- console.log A runs first.
- `setTimeout()` starts and waits for 2 seconds.
- `console.log("C")` runs immediately.
- After the timer finishes the callback moves to the Callback Queue.
- The Event Loop waits until the Call Stack is empty.
- It then moves the callback to the Call Stack and "B" is printed.


