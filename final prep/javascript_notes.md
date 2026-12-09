# JAVASCRIPT INTERVIEW PREPARATION – COMPLETE NOTES

**Target:** React / Full Stack MERN Developer Interview

**Level:** Fundamentals to 3–3.5 years expected technical depth

**Focus:** Frequently asked questions, scenario-based questions, practical coding, debugging and modern JavaScript.

### How to use these notes

* Category A: Most important interview questions with short answers.

* Category A2: Scenario-based questions with explanations and solutions.

* Category B: Important concepts and differences to remember.

* Category C: Coding-round questions with solutions.

For important concepts, prepare a 1-second definition and a 2-second explanation with an example.

## CATEGORY A – MOST IMPORTANT INTERVIEW QUESTIONS

### 1. JavaScript Fundamentals

#### Q1. What is JavaScript?

JavaScript is a high-level, dynamically typed programming language primarily used to make web applications interactive.
It runs in browsers and also on servers using environments such as Node.js.

#### Q2. What are the main features of JavaScript?

* Dynamically typed.

* Supports object-oriented and functional programming.

* Single-threaded execution model for ordinary JavaScript code.

* Supports asynchronous programming.

* Uses prototypes for inheritance.

* Runs in browsers and server-side environments.

* Supports first-class functions.

#### Q3. Is JavaScript a compiled or interpreted language?

JavaScript engines commonly use a combination of interpretation and Just-In-Time (JIT) compilation.
For example, the V8 engine used by Chrome and Node.js can interpret and optimize code during execution.

#### Q4. Is JavaScript single-threaded?

Yes, ordinary JavaScript execution in a given agent is single-threaded. It executes one piece of JavaScript at a time on its call stack.
However, asynchronous operations, browser APIs, Node.js APIs and workers allow other work to happen without blocking the main JavaScript execution thread.

#### Q5. What is dynamically typed language?

In JavaScript, variable types are determined at runtime. We do not need to declare a variable's data type explicitly.

```
let value = 10;

value = "Hello";

value = true;
```

The same variable can hold different types of values.

#### Q6. What are JavaScript data types?

JavaScript has 7 primitive types:

1. String

2. Number

3. Boolean

4. Undefined

5. Null

6. BigInt

7. Symbol

And one non-primitive category:

* Object (including arrays and functions).

#### Q7. What is the difference between primitive and non-primitive data types?

**Primitive:**

* Stores a primitive value.

* Immutable as a value.

* Assigned and passed by value.

Examples: string, number, boolean.

**Non-primitive:**

* Objects can contain collections of properties and values.

* Variables hold references to objects.

* Objects are mutable.

Examples: objects, arrays and functions.

```
let a = 10;
let b = a;

b = 20;

console.log(a); // 10
```

Primitive value is copied.

```
const user1 = { name: "Balram" };
const user2 = user1;

user2.name = "Rahul";

console.log(user1.name); // Rahul
```

Both variables refer to the same object.

#### Q8. What is the difference between null and undefined?

**undefined:**
A variable has been declared but has not been assigned a value.

**null:**
An intentional absence of a value.

```
let a;
let b = null;

console.log(a); // undefined
console.log(b); // null
```

#### Q9. What is the typeof operator?

`typeof` returns a string representing the type of a value.

```
typeof "Hello";      // "string"
typeof 10;           // "number"
typeof true;         // "boolean"
typeof undefined;    // "undefined"
typeof {};           // "object"
typeof function(){}; // "function"
```

Important interview point:

```
typeof null; // "object"
```

This is a historical JavaScript behavior, not an indication that `null` is actually an object.

#### Q10. What is NaN?

`NaN` means Not-a-Number. It is a special numeric value that represents an invalid numeric result.

```js
console.log("hello" / 2);  // NaN
console.log(typeof NaN);   // "number"
console.log(NaN === NaN);  // false (NaN is the only value not equal to itself)
```

How to check it:

```js
Number.isNaN(NaN);      // true
Number.isNaN("hello");  // false
Object.is(NaN, NaN);    // true
```

#### Q11. What is the difference between isNaN() and Number.isNaN()?

* `isNaN()` converts the value to a number before checking.

* `Number.isNaN()` checks whether the value is actually the numeric `NaN` value without coercion.

```
isNaN("hello");        // true
Number.isNaN("hello"); // false
```

#### Q12. What is type coercion?

Type coercion means JavaScript automatically or explicitly converts a value from one type to another.

Implicit coercion:

```
console.log("5" + 2); // "52"
console.log("5" - 2); // 3
```

Explicit coercion:

```
Number("5"); // 5
String(10);  // "10"
Boolean(1);  // true
```

#### Q13. What is the difference between == and ===?

**`==` (loose equality):**
Compares values after performing type coercion when necessary.

**`===` (strict equality):**
Compares without type coercion. Types and values must match.

```
5 == "5";  // true
5 === "5"; // false
```

Prefer `===` in normal application code to avoid unexpected conversions.

#### Q14. What are truthy and falsy values?

Truthy values behave like `true` when converted to Boolean.
Falsy values behave like `false`.

Falsy values include:

* `false`

* `0`

* `-0`

* `0n`

* `""`

* `null`

* `undefined`

* `NaN`

Everything else is truthy, including empty arrays and empty objects.

```
Boolean([]); // true
Boolean({}); // true
Boolean(""); // false
Boolean(0);  // false
```

#### Q15. What is the difference between nullish coalescing (??) and OR (||)?

Both provide a fallback value, but they check different conditions.

`||` uses the fallback when the left side is falsy.
`??` uses the fallback only when the left side is `null` or `undefined`.

```
let count = 0;

console.log(count || 10); // 10
console.log(count ?? 10); // 0
```

Use `??` when zero, `false` or an empty string are valid values.

#### Q16. What is optional chaining (?.)?

Optional chaining safely accesses nested properties without throwing an error when an intermediate value is `null` or `undefined`.

```
const user = {};

console.log(user.address?.city); // undefined
```

Without optional chaining, accessing `user.address.city` would throw an error.

#### Q17. What is the difference between var, let and const?

**var:**

* Function-scoped.

* Can be redeclared.

* Can be reassigned.

* Hoisted and initialized with `undefined`.

**let:**

* Block-scoped.

* Cannot be redeclared in the same scope.

* Can be reassigned.

* Has a temporal dead zone before initialization.

**const:**

* Block-scoped.

* Cannot be redeclared or reassigned.

* Must be initialized when declared.

* Objects and arrays declared with `const` can still be mutated.

```
const user = { name: "John" };

user.name = "Rahul"; // Allowed

// user = {}; // Not allowed
```

#### Q18. What is the difference between let and const?

* `let` allows reassignment.

* `const` does not allow reassignment.

* Both are block-scoped.

Use `const` by default and `let` when reassignment is needed.

#### Q19. What is a template literal?

Template literals use backticks and support string interpolation and multiline strings.

```
const name = "John";

console.log(`Hello ${name}`);
```

#### Q20. What are spread and rest operators?

Both use `...`, but their purpose depends on where they are used.

**Spread:** Expands iterable values or object properties.

```
const a = [1, 2];
const b = [...a, 3, 4];

console.log(b); // [1, 2, 3, 4]
```

**Rest:** Collects multiple values into an array or object.

```
function sum(...numbers) {
  return numbers.reduce((total, num) => total + num, 0);
}

console.log(sum(1, 2, 3)); // 6
```

### 2. Scope, Hoisting and Execution Context

#### Q21. What is scope in JavaScript?

Scope determines where a variable or function can be accessed.

Types:

1. Global scope.

2. Function scope.

3. Block scope.

4. Module scope.

#### Q22. What is global scope?

A variable declared outside functions and blocks can generally be accessed throughout its relevant script or module environment.

```
const name = "John";

function greet() {
  console.log(name);
}
```

**Note:** Top-level declarations in JavaScript modules do not automatically become properties of the global object.

#### Q23. What is function scope?

Variables declared with `var`, `let` or `const` inside a function are accessible within that function, subject to their own block scopes.

#### Q24. What is block scope?

Block scope means variables declared with `let` and `const` are accessible only inside the block `{}` where they are declared.

```
{
  let a = 10;
  const b = 20;
}

// console.log(a); // ReferenceError
```

#### Q25. What is the difference between function scope and block scope?

* **Function scope:** Variable is available throughout its function.

* **Block scope:** Variable is available only inside its block.

`var` is function-scoped, while `let` and `const` are block-scoped.

#### Q26. What is hoisting?

Hoisting describes how JavaScript creates bindings for declarations before executing the code in a scope.

```
console.log(a); // undefined

var a = 10;
```

The declaration is processed before execution, but the assignment remains at its original position.

#### Q27. Are let and const also hoisted?

Yes. Their bindings are created when the scope is initialized, but they cannot be accessed before their declaration is evaluated.
This period is called the Temporal Dead Zone (TDZ).

```
console.log(a); // ReferenceError

let a = 10;
```

#### Q28. What is the Temporal Dead Zone?

The TDZ is the period between entering a scope and initializing a `let`, `const` or `class` binding.
Accessing the binding during this period causes a `ReferenceError`.

#### Q29. What is the difference between var and let hoisting?

```
console.log(a); // undefined
var a = 10;

console.log(b); // ReferenceError
let b = 20;
```

Both declarations are processed before execution, but `var` is initialized with `undefined` while `let` remains uninitialized until its declaration is evaluated.

#### Q30. What is an execution context?

An execution context is the environment in which JavaScript code is evaluated.

It contains information needed to execute code, such as:

* Variable and function bindings.

* Scope information.

* The current `this` value.

* Execution state.

Common types:

* Global execution context.

* Function execution context.

* Eval execution context.

Two phases:

1. **Creation phase:** bindings are created (this is where hoisting happens), the scope chain is set up and `this` is determined.

2. **Execution phase:** code runs line by line and values are assigned.

#### Q31. What is the call stack?

The call stack tracks function execution.
When a function is called, its execution context is pushed onto the stack. When it finishes, its context is popped.

```
function one() {
  two();
}

function two() {
  console.log("Hello");
}

one();
```

Execution order: `one()` → `two()` → console output → return.

#### Q32. What is lexical scope?

Lexical scope means a function's accessible variables are determined by where the function is written in the source code, not where it is called.

```
const name = "John";

function greet() {
  console.log(name);
}

greet(); // John
```

#### Q33. What is the scope chain?

When JavaScript cannot find a variable in the current scope, it looks in the outer lexical scope and continues outward until it finds the variable or reaches the global scope.
This process is called the scope chain.

#### Q34. What is a closure?

A closure is created when a function retains access to variables from its outer lexical scope, even after the outer function has finished executing.

```
function outer() {
  let count = 0;

  return function inner() {
    count++;
    console.log(count);
  };
}

const counter = outer();

counter(); // 1
counter(); // 2
```

The inner function remembers the `count` variable.

#### Q35. Why are closures used?

Closures are useful for:

* Data privacy.

* Maintaining state.

* Function factories.

* Event handlers.

* Callbacks.

* Debounce and throttle implementations.

#### Q36. What is the difference between closure and scope?

* Scope determines where a variable can be accessed.

* Closure describes how a function retains access to variables from its lexical environment.

### 3. Functions

#### Q37. What is a function in JavaScript?

A function is a reusable block of code designed to perform a specific task.

```
function greet() {
  console.log("Hello");
}

greet();
```

#### Q38. What are the different ways to create functions?

1. **Function declaration**

```
function greet() {
  return "Hello";
}
```

2. **Function expression**

```
const greet = function () {
  return "Hello";
};
```

3. **Arrow function**

```
const greet = () => {
  return "Hello";
};
```

4. **Method**

```
const user = {
  greet() {
    return "Hello";
  }
};
```

#### Q39. What is the difference between function declaration and function expression?

**Function declaration:**

* Uses the `function` keyword with a name.

* Can generally be called before its declaration because it is initialized during scope setup.

**Function expression:**

* Function is assigned to a variable.

* Its availability depends on how that variable is declared and initialized.

#### Q40. What is an arrow function?

Arrow functions provide shorter function syntax.

```
const add = (a, b) => a + b;
```

**Important:** Arrow functions do not have their own `this`, `arguments` or `prototype` property, and cannot be used as constructors.

#### Q41. What is the difference between normal functions and arrow functions?

**Normal functions:**

* Have their own `this` depending on how they are called.

* Have their own `arguments`.

* Can be used with `new` if constructable.

* Can be generators when declared with generator syntax.

**Arrow functions:**

* Inherit `this` from their surrounding lexical scope.

* Do not have their own `arguments`.

* Cannot be constructors.

* Cannot be generator functions.

#### Q42. What is a callback function?

A callback is a function passed to another function so it can be called later.

```
function greet(name, callback) {
  console.log(name);
  callback();
}

greet("John", function () {
  console.log("Welcome");
});
```

#### Q43. What is a higher-order function?

A higher-order function is a function that accepts another function as an argument or returns a function.

Examples:

* `map()`

* `filter()`

* `reduce()`

* `setTimeout()`

#### Q44. What is a pure function?

A pure function:

* Returns the same output for the same input.

* Does not cause observable side effects.

```
function add(a, b) {
  return a + b;
}
```

#### Q45. What are side effects?

Side effects are changes or interactions outside a function's return value.

Examples:

* Updating global variables.

* Modifying an object passed as an argument.

* Writing to a database.

* Updating the DOM.

* Making an API request.

#### Q46. What is an IIFE?

IIFE means Immediately Invoked Function Expression.
It is a function expression that runs immediately after being defined.

```
(function () {
  console.log("Executed immediately");
})();
```

Historically, it was used to create a private scope before modern module systems became common.

#### Q47. What is recursion?

Recursion occurs when a function calls itself until a base condition is met.

```
function factorial(n) {
  if (n <= 1) return 1;

  return n * factorial(n - 1);
}

console.log(factorial(5)); // 120
```

#### Q48. What is currying?

Currying transforms a function that accepts multiple arguments into a sequence of functions that each accept one argument.

```
function add(a) {
  return function (b) {
    return a + b;
  };
}

console.log(add(5)(3)); // 8
```

#### Q49. What is function composition?

Function composition combines smaller functions so the output of one function becomes the input of another.

```
const double = x => x * 2;
const addFive = x => x + 5;

const result = addFive(double(10));

console.log(result); // 25
```

#### Q50. What are default parameters?

Default parameters provide a fallback value when an argument is missing or `undefined`.

```
function greet(name = "Guest") {
  console.log(name);
}

greet(); // Guest
```

#### Q51. What is the arguments object?

The `arguments` object is an array-like object available inside traditional non-arrow functions. It contains the arguments passed to the function.

```
function show() {
  console.log(arguments);
}

show(10, 20, 30);
```

It is not a real array. Arrow functions do not have their own `arguments` object.

### 4. The this Keyword

#### Q52. What is this in JavaScript?

`this` refers to the value determined by how a function is called.
Its value depends on the calling context.

#### Q53. What is this inside an object method?

When a regular function is called as an object method, `this` generally refers to the object before the dot.

```
const user = {
  name: "John",

  greet() {
    console.log(this.name);
  }
};

user.greet(); // John
```

#### Q54. What is this inside an arrow function?

Arrow functions do not create their own `this`. They use `this` from their surrounding lexical environment.

#### Q55. What are call(), apply() and bind()?

They control the `this` value for a regular function.

* **`call()`:** Calls the function immediately with arguments passed individually.

* **`apply()`:** Calls the function immediately with arguments passed as an array-like value.

* **`bind()`:** Returns a new function with a fixed `this` value and optionally preset arguments.

```
function greet(city) {
  console.log(this.name, city);
}

const user = { name: "John" };

greet.call(user, "Mumbai");

greet.apply(user, ["Mumbai"]);

const newGreet = greet.bind(user, "Mumbai");

newGreet();
```

#### Q56. What happens to this in a regular standalone function?

In strict mode, `this` is `undefined` when a regular function is called without an owning object.
In non-strict mode, it is generally substituted with the global object.

#### Q57. What is the difference between this in an arrow function and a normal function?

* **Normal function:** `this` depends on how the function is called.

* **Arrow function:** `this` is inherited from the surrounding lexical scope.

### 5. Arrays and Array Methods

#### Q58. What is an array?

An array is an ordered collection of values.

```
const numbers = [10, 20, 30];
```

Arrays can contain values of different types.

#### Q59. What is the difference between map() and forEach()?

**`map()`:**

* Iterates over array elements.

* Returns a new array containing callback results.

* Does not modify the original array by itself.

**`forEach()`:**

* Executes a callback for each element.

* Returns `undefined`.

* Commonly used for side effects.

```
const numbers = [1, 2, 3];

const doubled = numbers.map(num => num * 2);

numbers.forEach(num => console.log(num));
```

#### Q60. What is filter()?

`filter()` returns a new array containing elements that pass a condition.

```
const numbers = [1, 2, 3, 4];

const result = numbers.filter(num => num > 2);

console.log(result); // [3, 4]
```

#### Q61. What is reduce()?

`reduce()` processes array elements and combines them into a single accumulated result.

```
const numbers = [1, 2, 3, 4];

const total = numbers.reduce((acc, curr) => {
  return acc + curr;
}, 0);

console.log(total); // 10
```

#### Q62. What is the difference between map(), filter() and reduce()?

* `map()`: Transforms every element and returns a new array.

* `filter()`: Selects matching elements and returns a new array.

* `reduce()`: Combines elements into an accumulated result.

#### Q63. What is find()?

`find()` returns the first element that satisfies a condition.
If none matches, it returns `undefined`.

```
const users = [
  { id: 1, name: "John" },
  { id: 2, name: "Rahul" }
];

const user = users.find(user => user.id === 2);
```

#### Q64. What is the difference between find() and filter()?

* `find()` returns the first matching element.

* `filter()` returns all matching elements in a new array.

#### Q65. What is some()?

`some()` checks whether at least one element satisfies a condition.

```
[1, 2, 3].some(num => num > 2); // true
```

#### Q66. What is every()?

`every()` checks whether all elements satisfy a condition.

```
[2, 4, 6].every(num => num % 2 === 0); // true
```

#### Q67. What is the difference between some() and every()?

* `some()` returns `true` if at least one element matches.

* `every()` returns `true` only if all elements match.

#### Q68. What is the difference between slice() and splice()?

**`slice()`:**

* Returns a shallow copy of a selected portion.

* Does not modify the original array.

**`splice()`:**

* Adds, removes or replaces elements.

* Mutates the original array.

```
const arr = [1, 2, 3, 4];

console.log(arr.slice(1, 3)); // [2, 3]

arr.splice(1, 2);

console.log(arr); // [1, 4]
```

#### Q69. What is the difference between push() and unshift()?

* `push()` adds elements at the end.

* `unshift()` adds elements at the beginning.

Both mutate the original array.

#### Q70. What is the difference between pop() and shift()?

* `pop()` removes the last element.

* `shift()` removes the first element.

Both mutate the original array.

#### Q71. What is sort()?

`sort()` sorts array elements in place (it mutates the array) and returns the same array. The sort is stable.

By default, it converts values to strings and compares them:

```js
const nums = [25, 100, 1];
nums.sort();
console.log(nums); // [1, 100, 25]   ("1" < "100" < "25" as strings)
```

Numeric sort:

```js
nums.sort((a, b) => a - b); // ascending  → [1, 25, 100]
nums.sort((a, b) => b - a); // descending → [100, 25, 1]
```

For a non-mutating version, use `toSorted()`.

#### Q72. What is the difference between includes() and indexOf()?

* `includes()` returns `true` or `false`.

* `indexOf()` returns the first matching index or `-1`.

#### Q73. What is flat()?

`flat()` creates a new array with nested arrays flattened to a specified depth.

```
const arr = [1, [2, [3, 4]]];

console.log(arr.flat(2)); // [1, 2, 3, 4]
```

#### Q74. What is flatMap()?

`flatMap()` maps each element and flattens the result by one level.

```
const arr = [1, 2, 3];

const result = arr.flatMap(num => [num, num * 2]);

console.log(result); // [1, 2, 2, 4, 3, 6]
```

### 6. Objects and ES6 Features

#### Q75. What is an object in JavaScript?

An object is a collection of key-value pairs.

```
const user = {
  name: "John",
  age: 25
};
```

#### Q76. How do you access object properties?

Using dot notation:

```
user.name;
```

Using bracket notation:

```
user["name"];
```

Bracket notation is useful for dynamic property names.

#### Q77. What is object destructuring?

It extracts properties from an object into variables.

```
const user = {
  name: "John",
  age: 25
};

const { name, age } = user;
```

#### Q78. What is array destructuring?

It extracts values from an array into variables.

```
const numbers = [10, 20];

const [first, second] = numbers;
```

#### Q79. What is object spread?

It copies enumerable own properties into a new object.

```
const user = { name: "John" };

const updatedUser = {
  ...user,
  age: 25
};
```

#### Q80. What is the difference between Object.keys(), Object.values() and Object.entries()?

* `Object.keys()` returns an array of property names.

* `Object.values()` returns an array of property values.

* `Object.entries()` returns an array of key-value pairs.

#### Q81. What is Object.assign()?

`Object.assign()` copies enumerable own properties from source objects into a target object.

```
const user = { name: "John" };

const updated = Object.assign({}, user, { age: 25 });
```

It performs a shallow copy.

#### Q82. What is the difference between Object.freeze() and Object.seal()?

**`Object.freeze()`:**

* Prevents adding or removing properties.

* Prevents changing existing property values.

* Prevents reconfiguring properties.

**`Object.seal()`:**

* Prevents adding or removing properties.

* Existing writable properties can still be changed.

Both are shallow operations.

#### Q83. What is the difference between Map and Object?

**Object:**

* Stores key-value properties.

* Property keys are strings or symbols.

* Has object-specific behavior and prototype considerations.

**Map:**

* Supports keys of any value type.

* Maintains insertion order.

* Provides `size`, `set()`, `get()`, `has()` and `delete()`.

#### Q84. What is Set?

A `Set` stores unique values.

```
const numbers = new Set([1, 2, 2, 3]);

console.log([...numbers]); // [1, 2, 3]
```

Useful for removing duplicate values.

#### Q85. What is the difference between Map and Set?

* `Map` stores key-value pairs.

* `Set` stores unique values.

#### Q86. What is a Symbol?

`Symbol` is a primitive type used to create unique identifiers.

```
const id = Symbol("id");
```

Two symbols with the same description are still different symbols.

#### Q87. What is BigInt?

`BigInt` represents integers larger than the safe integer range of `Number`.

```
const bigNumber = 12345678901234567890n;
```

`BigInt` and `Number` cannot be directly mixed in arithmetic operations.

#### Q88. What is structuredClone()?

`structuredClone()` creates a deep copy of supported values using the structured clone algorithm.

```
const original = {
  user: {
    name: "John"
  }
};

const copy = structuredClone(original);
```

It supports many built-in types and circular references, but not every JavaScript value or function.

#### Q89. What is the difference between shallow copy and deep copy?

**Shallow copy:**
Copies only the first level. Nested objects remain shared references.

**Deep copy:**
Creates independent copies of nested supported data.

```
const original = {
  name: "John",
  address: {
    city: "Mumbai"
  }
};

const shallow = { ...original };

shallow.address.city = "Pune";

console.log(original.address.city); // Pune
```

A deep copy of supported data:

```
const deep = structuredClone(original);
```

#### Q90. What is immutability?

Immutability means not modifying existing data directly.
Instead, create a new value with the required changes.

```
const user = {
  name: "John",
  age: 25
};

const updatedUser = {
  ...user,
  age: 26
};
```

This is especially important in React state management.

### 7. Prototypes, Classes and OOP

#### Q91. What is a prototype in JavaScript?

A prototype is an object from which another object can inherit properties and methods.
JavaScript uses prototype-based inheritance.

#### Q92. What is the prototype chain?

When a property is not found on an object, JavaScript searches its prototype, then that prototype's prototype, and continues until it finds the property or reaches `null`.
This is called the prototype chain.

#### Q93. What is prototypal inheritance?

Prototypal inheritance allows objects to inherit properties and methods from other objects through their prototype chain.

#### Q94. What is a constructor function?

A constructor function is a regular function intended to be called with `new` to create and initialize an object.

```
function User(name) {
  this.name = name;
}

const user = new User("John");
```

#### Q95. What does the new keyword do?

When used with a constructor function, `new`:

1. Creates a new object.

2. Links its prototype to the constructor's prototype.

3. Calls the constructor with `this` referring to the new object.

4. Returns the new object, unless the constructor explicitly returns another object.

#### Q96. What are classes in JavaScript?

Classes provide a cleaner syntax for creating objects and working with prototype-based inheritance.

```
class User {
  constructor(name) {
    this.name = name;
  }

  greet() {
    return `Hello ${this.name}`;
  }
}

const user = new User("John");
```

#### Q97. What is the difference between class and constructor function?

* Constructor functions are the traditional way of creating objects with `new`.

* Classes provide modern syntax for constructors, methods and inheritance.

* Both use JavaScript's prototype-based inheritance model.

* Class bodies execute in strict mode.

* Both use JavaScript's prototype-based inheritance. A class is syntax over the same mechanism.

* A class cannot be called without `new`. A constructor function can (and `this` becomes wrong).

* Classes are not hoisted like functions. They stay in the temporal dead zone until declared.

* Class bodies always run in strict mode.

* Class methods are non-enumerable. Methods added to a constructor's prototype are enumerable by default.

#### Q98. What is inheritance in JavaScript?

Inheritance allows one class to reuse or extend the behavior of another class.

```
class Animal {
  speak() {
    console.log("Animal sound");
  }
}

class Dog extends Animal {
  bark() {
    console.log("Woof");
  }
}
```

#### Q99. What is super?

`super` is used in derived classes to call parent class constructors or methods.

```
class Animal {
  constructor(name) {
    this.name = name;
  }
}

class Dog extends Animal {
  constructor(name) {
    super(name);
  }
}
```

#### Q100. What is encapsulation?

Encapsulation means keeping data and related behavior together while controlling access to internal details.
JavaScript supports private class fields using `#`.

```
class BankAccount {
  #balance = 1000;

  getBalance() {
    return this.#balance;
  }
}
```

#### Q101. What is polymorphism?

Polymorphism means different objects can provide different implementations of the same method interface.

```
class Animal {
  speak() {
    console.log("Sound");
  }
}

class Dog extends Animal {
  speak() {
    console.log("Bark");
  }
}
```

### 8. Asynchronous JavaScript

#### Q102. What is synchronous programming?

Synchronous code executes one operation after another. Each operation completes before the next statement in that execution flow proceeds.

```
console.log("First");
console.log("Second");
console.log("Third");
```

Output:

```
First
Second
Third
```

#### Q103. What is asynchronous programming?

Asynchronous programming allows an operation to be started without blocking the surrounding execution while waiting for its completion.

Examples:

* API requests.

* Timers.

* File operations.

* Database operations.

#### Q104. What is the difference between synchronous and asynchronous code?

**Synchronous:**

* Executes in sequence.

* A long-running operation can block further execution on that thread.

**Asynchronous:**

* Allows other work to continue while an operation is pending.

* Results are handled later through callbacks, promises or async/await.

#### Q105. What is callback hell?

Callback hell occurs when multiple nested callbacks make asynchronous code difficult to read and maintain.
It can be reduced using Promises and async/await.

#### Q106. What is a Promise?

A Promise is an object representing the eventual success or failure of an asynchronous operation.

It has three states:

1. Pending.

2. Fulfilled.

3. Rejected.

```
const promise = new Promise((resolve, reject) => {
  resolve("Success");
});
```

#### Q107. What is resolve and reject?

* `resolve()` fulfills a promise with a value or adopts the state of another promise/thenable.

* `reject()` rejects a promise with a reason.

#### Q108. What is then()?

`then()` attaches fulfillment and optional rejection handlers to a Promise.
It returns a new Promise.

```
fetch("/api/users")
  .then(response => response.json())
  .then(data => console.log(data));
```

#### Q109. What is catch()?

`catch()` handles a rejected Promise in a Promise chain.

```
fetch("/api/users")
  .catch(error => console.log(error));
```

It is shorthand for `then(undefined, onRejected)`.

#### Q110. What is finally()?

`finally()` executes after a Promise settles, whether fulfilled or rejected.
It is commonly used for cleanup.

```
fetch("/api/users")
  .finally(() => {
    console.log("Request finished");
  });
```

#### Q111. What is Promise chaining?

Promise chaining connects multiple asynchronous operations using `.then()`.

```
getUser()
  .then(user => getOrders(user.id))
  .then(orders => console.log(orders))
  .catch(error => console.log(error));
```

Each `.then()` returns a new Promise.

#### Q112. What is async/await?

`async` and `await` provide syntax for writing Promise-based asynchronous code in a more readable way.

```
async function getUsers() {
  const response = await fetch("/api/users");
  const data = await response.json();

  return data;
}
```

#### Q113. Does an async function always return a Promise?

Yes. An `async` function always returns a Promise.
If it returns a normal value, that value becomes the fulfillment value of the returned Promise.

```
async function getNumber() {
  return 10;
}

getNumber().then(value => console.log(value)); // 10
```

#### Q114. Does await work only with Promises?

No. `await` can be used with Promises, thenables and ordinary values.
If given an ordinary value, it behaves like an already-fulfilled awaited value.

#### Q115. Does await block JavaScript execution?

No. `await` pauses the surrounding `async` function until the awaited value settles. It does not block the entire JavaScript thread.
Other work can continue while the Promise is pe