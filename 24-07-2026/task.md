# Day 2 - JavaScript Variables and Data Types

## Topics Covered

- var
- let
- const
- Hoisting
- Temporal Dead Zone (TDZ)
- Lexical Scope
- Closures
- Primitive vs Reference Types
- typeof
- Type Conversion
- Type Coercion

### var

The `var` keyword is the old way of declaring variables. Variables declared with var are functionscoped (accessible throughout the function). A variable declared with var can be updated and redeclared.

## Example
var city = "Lahore";
var city = "Karachi";
console.log(city);
## Output
Karachi
## Explanation

- var allows redeclaration.
- The second value replaces the first one.
-  so var is less preferred in modern JavaScript.

## let
The let keyword was introduced in ES6. It is blockscoped (exists inside the block where it is declared). A variable with let can be updated but cannot be redeclared in the same scope.
## Example
let age = 20;
age = 21;
console.log(age);
## Output
21
## Explanation
- let allows updating the value.
- It does not allow redeclaring the same variable in the same scope.
- It is safer than var.

## const
The const keyword is also blockscoped. It is used for variables whose values should not be reassigned after initialization.
## Example
const country = "Pakistan";
country = "Canada";
## Output
TypeError
## Explanation
- const variables cannot be reassigned.
- They must be initialized when declared.
- It is commonly used for fixed values.


## Hoisting
It is JS default behavior of moving declarations to the top of their scope before executing the code.
Variables with var are hoisted and initialized with undefined.
Variables declared with `let` and `const` are also hoisted but cannot be accessed before initialization.
## Example
console.log(a);
var a = 10;
## Output
undefined



## Temporal Dead Zone (TDZ)
The Temporal Dead Zone is the time between entering a block and initializing a variable declared with `let` or `const`.
During this period the variable exists but cannot be accessed.
## Example
console.log(name);
let name = "Ali";
## Output
ReferenceError
## Explanation
The variable is inside the TDZ until its declaration line is reached.


## Lexical Scope
Lexical Scope means a function can access variables from its own scope and from its parent scope.
## Example
let language = "JavaScript";
function learn() {
    console.log(language);
}
learn();
## Output
JavaScript


## Closures
A Closure is created when an inner function remembers the variables of its outer function even after the outer function has finished executing.
## Example
function outer() {
let count = 0;
function inner() {
count++;
console.log(count);
 }
 return inner;

}
const counter = outer();
counter();
counter();
## Output
1
2
## Explanation
The inner function remembers the value of `count` even after the outer function has finished.


### Primitive vs Reference Types

JavaScript data types are divided into two categories.

## Primitive Data Types

Primitive values store the actual value.

They include:

- String
- Number
- Boolean
- Undefined
- Null
- Symbol
- BigInt

### Example
let name = "Ali";
let age = 20;
let isStudent = true;
## Explanation
Primitive values are copied by value.

## Reference Data Types
Reference values store a reference (memory address) instead of the actual value.
They include:
- Object
- Array
- Function
## Example
let student = {
    name: "Ali",
age: 20
};
## Explanation
Reference values point to objects stored in memory.


## typeof Operator

The typeof operator is used to check the data type of a value.
## Example
console.log(typeof "Hello");
console.log(typeof 25);
console.log(typeof true);
## Output
string
number
boolean

## Type Conversion
Type Conversion means converting one data type into another 
## Example
let num = Number("25");
console.log(num);
## Output
25      //string converted to number



## Type Coercion
Type Coercion is the automatic conversion of data types performed by JavaScript.
## Example
console.log("5" + 2);
console.log("5" - 2);
## Output
52
3
## Explanation
- In `"5" + 2`, JavaScript converts the number into a string.
- In `"5" - 2`, JavaScript converts the string into a number.
