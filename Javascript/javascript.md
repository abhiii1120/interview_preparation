## 1. What is the difference between `let`, `const`, and `var`?

### `var`

`var` is a function-scoped variable, which means it can be accessed throughout the function where it is declared without being bound by `{}`. `var` is hoisted, declared as `undefined` at the time of initialization, and can be changed.

**Example:**

```javascript
function test() {
  if (true) {
    var a = 10;
  }

  console.log(a); // 10
}
test();
```

### `let` and `const`

`let` and `const` are block-scoped variables, which means they are available only inside the scope (`{}`) in which they are declared. They are both hoisted too, but they are unavailable until a value is assigned to them and return a `ReferenceError` if we try to access them before. `let` can be reassigned, while `const` cannot; however, we can mutate an object of a `const` variable.

**Example:**

```javascript
function test() {
  if (true) {
    let a = 10;
    const b = 20;
    console.log(a); // 10
    console.log(b); // 20
  }
  console.log(a); // ReferenceError
  console.log(b); // ReferenceError
}
```

## 2. What is hoisting? What is the Temporal Dead Zone?

### Hoisting

Hoisting in JavaScript is a behaviour where JavaScript processes variables and functions before executing the code. JavaScript makes declarations available in their scope before the code runs.

**Example:**

```javascript
function test() {
  console.log(a); // undefined
  var a; // declaration is hoisted
  console.log(a); // undefined
  a = 10; // assignment happens here
  console.log(a); // 10
}
test();
```

Only the declaration is hoisted, not the assignment.

**Example:**

```javascript
function test() {
  console.log(a); // ReferenceError
  let a = 10;
  console.log(b); // ReferenceError
  const b = 20;
}
test();
```

### Hoisting in Variables

Functions in JavaScript are fully hoisted, whereas function expressions work differently: at the start, they are initialized using variables, so variable rules are applied first, and after initialization, function rules apply.

**Example: Working hoisting example**

```javascript
test();

function test() {
  console.log("hello this hoisting works");
}
```

**Example: Function expression**

```javascript
test();

const test = function () {
  console.log(
    "hello this cant be hoisted as it is hoisted as const variables first",
  );
};
```

### Temporal Dead Zone

The TDZ is the time between the declaration and initialization of `let` and `const` variables.

**Example:**

```javascript
{
  // inside call stack
  let a; // declaration hoisted here
  //
  // TDZ
  //
  console.log(a); // ReferenceError
  //
  a = 10; // TDZ ends
  console.log(a); // 10
}
```

## 3. What is a closure? Give a practical example.

A closure is a function that remembers and has access to variables of the outer function even after the outer function has finished executing.

**Example:**

```javascript
function test() {
  let a = 10;

  return () => {
    a++;
    console.log(a);
  };
}

let increment = test();
increment();
increment();
```

## 4. Explain the event loop, call stack, microtask queue, and macrotask queue.

### Event Loop

JavaScript is single-threaded, which means it can handle one synchronous JavaScript function at a time on its main thread. But JavaScript can still handle asynchronous operations such as `setTimeout()`, `setInterval()`, Promises, and DOM events. That's where the event loop comes in.

The event loop is a mechanism that coordinates the call stack and asynchronous task queue. Its job is to check:

1. Is the call stack empty?
2. Are there any pending microtasks?
3. Are there any eligible macrotasks?

This helps JavaScript run asynchronous callbacks without blocking synchronous code.

### Call Stack

The call stack is where JavaScript keeps track of which function is currently executing. It follows the LIFO principle.

### Microtask Queue

The microtask queue stores higher-priority asynchronous callbacks (e.g., Promises).

### Macrotask Queue

The macrotask queue stores callbacks that are scheduled to execute later (e.g., `setInterval()`, `setTimeout()`, and DOM events).

## 5. What is the difference between `==` and `===`?

- `==` converts types before comparing, so `'5' == 5` is `true`.
- `===` compares both type and value with no conversion, so `'5' === 5` is `false`.

Always use `===`.

## 6. What are the different ways `this` is determined?

In JavaScript, `this` refers to the execution context of the function. Its value depends on how the function is called. There are 5 important ways in which JavaScript determines the value of `this`.

### 1. Global Context (Default Binding)

When `this` is used outside a function, it is in the global scope (e.g., `console.log(this)`).

- If we use `this` in a browser in non-strict mode, it refers to the global `window` object.
- In strict mode, it refers to `undefined`.

**Example:**

```javascript
console.log(this);
```

### 2. Implicit Binding (Object Method)

When a function is called as a method of an object, `this` refers to the object immediately before the dot.

**Example:**

```javascript
const user = {
  name: "abhinay",
  greet: function () {
    console.log(this.name);
  },
};
user.greet();
```

### 3. Explicit Binding (`call`, `apply`, `bind`)

We can manually decide what `this` should refer to using three methods:

#### a. `call()`

Calls a function immediately and passes arguments individually.

**Example:**

```javascript
function greet(city) {
  console.log(this.name + " from " + city);
}

const user = {
  name: "abhinay",
};

greet.call(user, "Navi mumbai"); // abhinay from Navi mumbai
```

#### b. `apply()`

Works like `call()`, but arguments are passed as an array.

**Example:**

```javascript
function greet(city, country) {
  console.log(this.name + " from " + city + " " + country);
}

const user = {
  name: "abhinay",
};

greet.apply(user, ["Navi mumbai", "india"]); // abhinay from Navi mumbai
```

#### c. `bind()`

Returns a new function with `this` permanently bound to the supplied object (for ordinary functions).

**Example:**

```javascript
function greet() {
  console.log(this.name);
}

const user = {
  name: "abbhinay",
};

const newFunc = greet.bind(user);

newFunc();
```

### 4. Constructor Binding (`new` Keyword)

When a function is called using `new`, JavaScript creates a new object and `this` refers to that newly created object.

**Example:**

```javascript
function Person(name) {
  this.name = name;
}

const person1 = new Person("abhinay");
console.log(person1.name); // abhinay
```

**What actually happens?**

1. A new object is created.
2. The constructor's `this` points to that object.
3. Properties are added to the new object.
4. The new object is returned (unless the constructor explicitly returns another object).

### 5. Arrow Functions (Lexical Binding)

Arrow functions behave differently from regular functions. Arrow functions do not have their own `this`. They inherit `this` from their surrounding lexical scope.

**Example:**

```javascript
const user = {
  name: "abhinay",
  greet: function () {
    const inner = () => {
      console.log(this.name);
    };
    inner();
  },
};

user.greet(); // abhinay
```

**Why?**

`greet()` is called as an object method. Therefore, `this` inside `greet()` refers to `user`. The arrow function inherits that same `this`.

| Binding     | When it happens         | `this` refers to             |
| :---------- | :---------------------- | :--------------------------- |
| Default     | Regular function call   | Global object or `undefined` |
| Implicit    | `object.method()`       | Object before the dot        |
| Explicit    | `call`, `apply`, `bind` | Explicitly supplied object   |
| Constructor | `new Function()`        | Newly created object         |
| Arrow       | Arrow function          | Inherited lexical `this`     |

## 7. Explain `call`, `apply`, and `bind`

In JavaScript, `call()`, `apply()`, and `bind()` are methods used to explicitly set the value of `this` inside a function.

### 1. `call()`

The `call()` method invokes a function immediately and allows us to specify what `this` should refer to.

**Example:**

```javascript
function greet(city, country) {
  console.log(`${this.name} lives in ${country}, ${city}`);
}

const user = {
  name: "abhinay",
};

greet.call(user, "navi mumbai", "india"); // abhinay lives in india, navi mumbai
```

**How does it work?**

- `call()` sets `this` to `user`.
- `city` receives `"navi mumbai"`.
- `country` receives `"india"`.
- The function executes immediately.

### 2. `apply()`

The `apply()` method works exactly like `call()`, but the main difference is how we pass arguments. `apply()` takes arguments as an array.

**Example:**

```javascript
function greet(city, country) {
  console.log(`${this.name} lives in ${country}, ${city}`);
}

const user = {
  name: "abhinay",
};

greet.apply(user, ["navi mumbai", "india"]); // abhinay lives in india, navi mumbai
```

### 3. `bind()`

The `bind()` method is different from `call()` and `apply()`. Instead of executing the function immediately, `bind()` returns a new function with `this` permanently associated with the specified object.

**Example:**

```javascript
const user = {
  name: "abhinay",
};

function greet(city, country) {
  console.log(`${this.name} from ${country}, ${city}`);
}

const newGreet = greet.bind(user, "navi mumbai", "india");

// function hasn't executed yet

newGreet(); // abhinay from india, navi mumbai
```

**How does it work?**

1. `bind()` creates a new function.
2. It remembers the specified `this` value.
3. It can also remember some arguments.
4. The function executes when you call the returned function.

## 8. Types of Functions in JavaScript. Difference between Arrow and Regular Functions

JavaScript has several ways to define and use functions.

### 1. Function Declaration

A function declared using the `function` keyword with a function name.

**Example:**

```javascript
function greet() {
  console.log("Hello user");
}

greet(); // Hello user
```

- Has a function name.
- Supports hoisting.
- Can be called before its declaration.

**Example:**

```javascript
greet(); // Hello user

function greet() {
  console.log("Hello user");
}
```

This works because function declarations are hoisted.

### 2. Function Expression

A function assigned to a variable.

**Example:**

```javascript
const greet = function () {
  console.log("hello world");
};

greet(); // hello world
```

- The variable declaration follows its own hoisting rules.
- Cannot be called before the variable is initialized.

### 3. Arrow Function

Introduced in ES6 (2015). Arrow functions provide a shorter syntax for writing functions.

**Example:**

```javascript
const greet = () => {
  console.log("hello world");
};

greet();
```

For a single expression, we can use an implicit return.

**Example:**

```javascript
const add = (a, b) => a + b;

console.log(add(10, 20)); // 30
```

- Has a shorter syntax.
- Does not have its own `this`.
- Does not have its own `arguments` object.
- Cannot be used as a constructor with `new`.

### 4. Anonymous Function

A function without a name.

**Example:**

```javascript
setTimeout(function () {
  console.log("hello world");
}, 1000);
```

Here, the function passed to `setTimeout()` is anonymous. Anonymous functions are commonly used as callbacks.

### 5. Named Function Expression

A function expression with its own name.

**Example:**

```javascript
const greet = function sayHello() {
  console.log("hello world");
};

greet(); // hello world
```

- `greet` is the variable holding the function.
- `sayHello` is the function's internal name.
- `sayHello()` cannot normally be called from outside this function expression.

### 6. Immediately Invoked Function Expression (IIFE)

An IIFE is a function that executes immediately after it is created.

**Example:**

```javascript
(function () {
  console.log("run immediately");
})();
```

**Why use an IIFE?**

- To create a private scope.
- To avoid polluting the global scope.
- To execute initialization code immediately.

### 7. Callback Function

A callback is a function passed as an argument to another function so that it can be called by that function. Callbacks can be synchronous or asynchronous.

**Example:**

```javascript
function greet(name) {
  console.log(`hello ${name}`);
}

function processUser(callback) {
  callback("abhinay");
}

processUser(greet); // hello abhinay
```

### 8. Higher-Order Function

A higher-order function is a function that accepts another function as an argument or returns another function.

**Example:**

```javascript
function calculate(a, b, operation) {
  return operation(a, b);
}

function add(a, b) {
  return a + b;
}

console.log(calculate(10, 5, add)); // 15
```

Other common examples include:

- `map()`
- `filter()`
- `reduce()`

### 9. Constructor Function

A regular function used with the `new` keyword to create objects.

**Example:**

```javascript
function Person(name, age) {
  this.name = name;
  this.age = age;
}

const newPerson = new Person("abhinay", 10);
console.log(newPerson.name); // abhinay
```

### 10. Generator Function

A generator function can pause and resume its execution using `yield`.

**Example:**

```javascript
function* numbers() {
  yield 1;
  yield 2;
  yield 3;
}

const result = numbers();

console.log(result.next()); // { value: 1, done: false }
console.log(result.next()); // { value: 2, done: false }
```

Generator functions are useful for creating iterators and controlling sequences of execution.

### Regular Function vs Arrow Function

#### 1. Syntax Difference

**Regular function:**

```javascript
function add(a, b) {
  return a + b;
}
```

**Arrow function:**

```javascript
const add = (a, b) => a + b;
```

Arrow functions provide a shorter syntax.

#### 2. Difference in `this`

- Regular functions have their own `this`, based on how they are called.
- Arrow functions don't have their own `this`. They inherit it from their surrounding lexical scope.

#### 3. Difference in `arguments`

Regular functions have their own `arguments` object.

**Example:**

```javascript
function show() {
  console.log(arguments);
}

show(10, 20, 30); // [10, 20, 30]
```

Arrow functions don't have their own `arguments`.

**Example:**

```javascript
const show = () => {
  console.log(arguments);
};

show(10, 20, 30); // ReferenceError
```

This may result in a `ReferenceError` if there is no `arguments` binding in the surrounding scope.

#### 4. Difference in Hoisting

Regular function declarations are fully hoisted.

**Example:**

```javascript
greet();

function greet() {
  console.log("hello");
}
```

This works.

Arrow functions are generally assigned to variables, so they follow the hoisting rules of those variables.

**Example:**

```javascript
greet(); // ReferenceError

const greet = () => {
  console.log("Hello");
};
```

#### 5. Can we use `new`?

- Regular functions can be used as constructors.
- Arrow functions cannot be used as constructors.

#### 6. Can we use `call()`, `apply()`, and `bind()`?

- We can use these three methods with regular functions.
- We cannot use these three methods with arrow functions as they don't have their own `this`.

#### 7. Difference in Return

**Regular function:**

```javascript
function add(a, b) {
  return a + b;
}
```

**Arrow function:**

```javascript
const add = (a, b) => a + b;
```

Arrow functions can implicitly return an expression when braces are omitted.

### When should you use which?

**Use regular functions when:**

- You need a constructor function.
- You need dynamic `this`.
- You need the `arguments` object.
- You are defining an object method that relies on its own `this`.

**Use arrow functions when:**

- Writing callbacks.
- Working with `map()`, `filter()`, and `reduce()`.
- You want to preserve the surrounding `this`.
- Writing short utility functions.

## 9. What is a Promise? What are its states?

A Promise is an object in JavaScript that represents the eventual completion or failure of an asynchronous operation.

**In simple words:**

A Promise is like a commitment that JavaScript will give you a result in the future—either:

- A successful result.
- An error or failure.

For example, imagine ordering food online:

1. You place an order.
2. The restaurant starts preparing it.
3. Your order is either delivered successfully or canceled.

### 1. What are the three states of a Promise?

A Promise has three states:

1. **Pending:** Initial state. The asynchronous operation is still in progress; it has not succeeded or failed yet.
2. **Fulfilled:** The asynchronous operation completed successfully, and the Promise has a result.
3. **Rejected:** The asynchronous operation failed, and the Promise has a rejection reason.

### 2. How to create a Promise?

We create a Promise using the `Promise` constructor.

**Example:**

```javascript
const promise = new Promise((resolve, reject) => {
  let success = true;

  if (success) {
    resolve("Operation successful");
  } else {
    reject("Operation failed");
  }
});
```

There are two important functions:

- `resolve()` — fulfills the Promise.
- `reject()` — rejects the Promise.

### 3. How to consume a Promise?

We generally use three methods:

- **a. `then()`:** `then()` executes when the Promise is fulfilled.
- **b. `catch()`:** `catch()` handles Promise rejection.
- **c. `finally()`:** `finally()` executes when the Promise settles, regardless of whether it was fulfilled or rejected.

**Example:**

```javascript
fetch("https://jsonplaceholder.typicode.com/user/1")
  .then((response) => response.json())
  .then((data) => {
    console.log(data);
  })
  .catch((error) => {
    console.log(error);
  })
  .finally(() => {
    console.log("Request completed");
  });
```

**Here's what happens:**

1. `fetch()` returns a Promise.
2. When the response arrives, the Promise fulfills with a `Response` object.
3. `response.json()` returns another Promise.
4. When JSON parsing completes, the next `then()` receives the data.
5. If an error occurs, `catch()` handles the rejection.
6. `finally()` executes when the chain settles.

### 4. Promise Methods

| Method                 | Purpose                                                           |
| :--------------------- | :---------------------------------------------------------------- |
| `Promise.all()`        | Waits for all Promises to fulfill; rejects if one rejects.        |
| `Promise.allSettled()` | Waits for all Promises to settle.                                 |
| `Promise.race()`       | Settles with the first Promise to settle.                         |
| `Promise.any()`        | Fulfills with the first fulfilled Promise; rejects if all reject. |

## 10. Explain `async`/`await` and how it relates to Promises.

`async`/`await` is a modern JavaScript syntax that makes working with Promises easier and more readable. It allows you to write asynchronous code that looks similar to synchronous code.

### 1. What is `async`?

The `async` keyword is used before the function declaration to make that function return a Promise.

**Example:**

```javascript
async function greet() {
  console.log("hello");
}

console.log(greet()); // Promise { 'Hello!' }
```

### 2. What is `await`?

The `await` keyword is used inside an `async` function to wait for a Promise to settle. If the Promise fulfills, `await` gives you its resolved value.

**Example:**

```javascript
function getData() {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log("data");
    }, 2000);
  });
}

async function displayData() {
  const result = await getData();
  console.log(result);
}

displayData(); // data
```

The main difference is the syntax:

| Promises                                | `async`/`await`                              |
| :-------------------------------------- | :------------------------------------------- |
| Uses `.then()`                          | Uses `await`                                 |
| Uses `.catch()`                         | Commonly uses `try...catch`                  |
| Can involve chained callbacks           | Reads more like sequential code              |
| Returns a Promise from async operations | An `async` function always returns a Promise |

### 3. Sequential vs Parallel Execution

**Sequential:**

```javascript
async function getData() {
  const user = await getUser();
  const posts = await getPosts();

  console.log(user, posts);
}
```

Here, `getPosts()` starts only after `getUser()` finishes.

**Parallel:**

```javascript
async function getData() {
  const [user, posts] = await Promise.all([getUser(), getPosts()]);

  console.log(user, posts);
}
```

Here, both operations start without waiting for one another, and `Promise.all()` waits for both to fulfill.

### 4. Important Interview Points

1. An `async` function always returns a Promise.
2. `await` can be used inside an `async` function.
3. `await` waits for a Promise to settle and gives its fulfillment value or throws its rejection reason.
4. `try...catch` handles errors when using `await`.
5. `async`/`await` is built on top of Promises; it does not replace them.
6. `Promise.all()` is useful when multiple independent asynchronous operations can run in parallel.

## 11. Difference between `Promise.all()`, `Promise.allSettled()`, `Promise.race()`, and `Promise.any()`

These four are important static methods of the JavaScript `Promise` object. They help us handle multiple Promises at the same time. The main difference is how they behave when Promises fulfill or reject.

### 1. `Promise.all()`

`Promise.all()` waits for all Promises to fulfill.

- If all Promises fulfill, it returns an array of their resolved values.
- If even one Promise rejects, the entire `Promise.all()` rejects immediately.
- The result array maintains the original input order.

**Example:**

```javascript
const p1 = Promise.resolve("Apple");
const p2 = Promise.resolve("Banana");
const p3 = Promise.resolve("Mango");

Promise.all([p1, p2, p3])
  .then((result) => {
    console.log(result);
  })
  .catch((error) => {
    console.log(error);
  });
```

**Output:**

```text
["Apple", "Banana", "Mango"]
```

**Example:**

```javascript
const p1 = Promise.resolve("Apple");
const p2 = Promise.reject("Banana");
const p3 = Promise.resolve("Mango");

Promise.all([p1, p2, p3])
  .then((result) => {
    console.log(result);
  })
  .catch((error) => {
    console.log(error);
  });
```

**Output:**

```text
Banana
```

The entire operation rejects because one Promise rejected. We use this when all operations must succeed to continue.

**Example:** Fetching user details, orders, and payment information when you need all three results.

### 2. `Promise.allSettled()`

`Promise.allSettled()` waits until every Promise has settled, regardless of whether it fulfilled or rejected.

- It waits for Promises to finish.
- It never rejects because an input Promise rejects.
- It returns an array containing the status and value or rejection reason for each Promise.

**Example:**

```javascript
const p1 = Promise.resolve("Apple");
const p2 = Promise.reject("Banana");
const p3 = Promise.resolve("Mango");

Promise.allSettled([p1, p2, p3]).then((result) => {
  console.log(result);
});
```

**Output:**

```javascript
[
  { status: "fulfilled", value: "Apple" },
  { status: "rejected", reason: "Banana" },
  { status: "fulfilled", value: "Mango" },
];
```

Even though one Promise rejected, we received results for all three. We use this when we want the results of every operation, even if some fail.

**Example:** Sending notifications to multiple users and checking which notifications succeeded or failed.

### 3. `Promise.race()`

`Promise.race()` settles as soon as the first input Promise settles. It doesn't matter whether that Promise fulfills or rejects.

- First fulfilled Promise → `race` fulfills.
- First rejected Promise → `race` rejects.

### 4. `Promise.any()`

`Promise.any()` fulfills as soon as the first input Promise fulfills.

- It ignores rejected Promises while waiting for a successful one.
- If at least one Promise fulfills, it returns the first fulfillment value.
- If all Promises reject, it rejects with an `AggregateError`.

### 5. Main Differences at a Glance

This is the most important table to remember for interviews.

| Method                 | Waits for               | Rejects when                           |
| :--------------------- | :---------------------- | :------------------------------------- |
| `Promise.all()`        | All fulfillments        | Any one rejects                        |
| `Promise.allSettled()` | All Promises settle     | Does not reject due to input rejection |
| `Promise.race()`       | First Promise to settle | First settled Promise rejects          |
| `Promise.any()`        | First fulfillment       | All Promises reject                    |

## 12. What is destructuring? What are the spread and rest operators?

### 1. Destructuring

Destructuring is a JavaScript feature that allows you to extract values from arrays or properties from objects and store them in variables.

#### a. Array Destructuring

**Example:**

```javascript
const arr = [10, 20, 30];

const a = arr[0];
const b = arr[1];
const c = arr[2];

console.log(a, b, c); // 10 20 30
```

Using destructuring:

```javascript
const arr = [10, 20, 30];

const [a, b, c] = arr;

console.log(a, b, c); // 10 20 30
```

Much cleaner!

#### b. Object Destructuring

**Example:**

```javascript
const obj = {
  name: "abhi",
  age: 22,
};

const name = obj.name;
const age = obj.age;

console.log(name, age);
```

Now with destructuring:

```javascript
const obj = {
  name: "abhi",
  age: 22,
};

const { name, age } = obj;

console.log(name, age);
```

### 2. Spread Operator (`...`)

The spread operator expands an iterable (like an array or string) or an object's enumerable properties into individual elements or properties. Think of it as unpacking.

#### a. Copying an Array

**Example:**

```javascript
const arr1 = [1, 2, 3];

const arr2 = [...arr1];
console.log(arr2); // [1, 2, 3]
```

#### b. Combining Arrays

**Example:**

```javascript
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];

const arr3 = [...arr1, ...arr2];
console.log(arr3); // [1, 2, 3, 4, 5, 6]
```

#### c. Adding Elements to an Array

**Example:**

```javascript
const arr = [1, 2, 3];

const result = [0, ...arr, 4];
console.log(result); // [0, 1, 2, 3, 4]
```

#### d. Copying Objects

**Example:**

```javascript
const user = {
  name: "abhinay",
  age: 22,
};

const newUser = { ...user };
console.log(newUser); // { name: 'abhinay', age: 22 }
```

### 3. Rest Operator (`...`)

The rest operator collects multiple values and combines them into a single array or object. Think of it as packing.

#### a. Rest in Array Destructuring

**Example:**

```javascript
const arr = [10, 20, 30, 40, 50];

const [first, second, ...rest] = arr;

console.log(first); // 10
console.log(second); // 20
console.log(rest); // [30, 40, 50]
```

Here, `...rest` collects all the remaining array elements into a new array.

#### b. Rest in Object Destructuring

**Example:**

```javascript
const user = {
  name: "abhinay",
  age: 22,
  city: "mumbai",
  country: "india",
};

const { name, ...rest } = user;

console.log(name); // abhinay
console.log(rest); // { age: 22, city: 'mumbai', country: 'india' }
```

#### c. Rest in Function Parameters

**Example:**

```javascript
function sum(...nums) {
  let total = 0;

  for (let num of nums) {
    total += num;
  }

  return total;
}

console.log(sum(10, 20)); // 30
console.log(sum(10, 20, 30)); // 60
```

| Feature       | Purpose        | Common Usage                          |
| :------------ | :------------- | :------------------------------------ |
| Destructuring | Extract values | Arrays and objects                    |
| Spread        | Expand values  | Copying and merging                   |
| Rest          | Collect values | Function parameters and destructuring |

## 13. What is the difference between shallow copy and deep copy? How do you deep clone an object?

### 1. Shallow Copy

A shallow copy creates a new object, but nested objects are still referenced from the original object.

**In simple words:**

- The outer object is copied.
- Nested objects are not independently copied.
- Changes to nested objects affect both the original and copied objects.

**Example:**

```javascript
const user1 = {
  name: "abhinay",
  address: {
    city: "navi mumbai",
  },
};

const user2 = { ...user1 };

user2.name = "blazeyy";
user2.address.city = "thane";

console.log(user1.name); // abhinay
console.log(user1.address.city); // thane
```

Because `{ ...user1 }` creates a new outer object, both objects reference the same nested `address` object.

**Common ways to create a shallow copy:**

```javascript
const copy1 = { ...original }; // using spread operator
const copy2 = Object.assign({}, original); // using Object.assign()
const copy3 = [...originalArray]; // using array spread
const copy4 = originalArray.slice(); // using slice()
```

All of these create shallow copies.

### 2. Deep Copy

A deep copy creates a completely independent copy of an object, including its nested objects.

**In simple words:**

- The outer object is copied.
- Nested objects are also copied.
- Changes to the copied object do not affect the original.

**Example:**

```javascript
const user1 = {
  name: "Abhinay",
  address: {
    city: "Navi mumbai",
  },
};

const user2 = structuredClone(user1);

user2.address.city = "Pune";

console.log(user1.address.city); // Navi mumbai
console.log(user2.address.city); // Pune
```

### 3. How to deep clone an object?

#### a. `structuredClone()`

JavaScript provides a built-in method called `structuredClone()`.

**Example:**

```javascript
const original = {
  name: "abhinay",
  address: {
    city: "Mumbai",
  },
  hobbies: ["coding", "reading"],
};

const copy = structuredClone(original);

copy.address.city = "Pune";
copy.hobbies.push("gaming");

console.log(original.address.city); // Mumbai
console.log(original.hobbies); // ["coding", "reading"]
```

- Supports nested objects.
- Supports arrays.
- Supports circular references.
- Supports several built-in types, such as `Date`, `Map`, and `Set`.
- It does not support every JavaScript value. For example, functions and DOM nodes cannot be cloned using it.

#### b. `JSON.parse()` and `JSON.stringify()`

This is an older technique.

**Example:**

```javascript
const original = {
  name: "Abhinay",
  address: {
    city: "Navi mumbai",
  },
};

const clone = JSON.parse(JSON.stringify(original));

clone.address.city = "Pune";

console.log(original.address.city); // Navi mumbai
console.log(clone.address.city); // Pune
```

**How does it work?**

- `JSON.stringify()` converts the object into a JSON string.
- `JSON.parse()` converts that string back into a new object.
- The new object has independently copied nested data.

**Limitations:**

It does not preserve:
- `undefined` values.
- Functions.
- `Symbol` properties.
- Dates as `Date` objects (they become strings).
- `Map` and `Set` objects.
- Circular references.

#### c. Manual Deep Cloning

**Example:**

```javascript
function deepClone(obj) {
  if (obj === null || typeof obj !== "object") {
    return obj;
  }

  const cloneObj = Array.isArray(obj) ? [] : {};

  for (let key in obj) {
    cloneObj[key] = deepClone(obj[key]);
  }

  return cloneObj;
}
```

This simple implementation is for basic objects and arrays. It doesn't correctly handle every JavaScript type, circular references, or special property descriptors. For general-purpose cloning, prefer `structuredClone()` when appropriate.

**Summary:** A shallow copy creates a new outer object but shares references to nested objects with the original. A deep copy creates independent copies of nested objects as well. In JavaScript, we can create shallow copies using the spread operator or `Object.assign()`. For deep cloning, we can use `structuredClone()`, which is preferred for supported data types. `JSON.parse(JSON.stringify())` is another option, but it has limitations with functions, `undefined`, `Date`, `Map`, `Set`, and circular references.

## 14. What is prototypal inheritance in JavaScript?

Prototypal inheritance is a mechanism in JavaScript through which one object can access the properties and methods of another object. In simple words, an object can inherit functionality from another object without having to copy all its properties and methods. JavaScript uses something called a prototype to achieve this.

### 1. What is a prototype?

Every JavaScript object has an internal link to another object called its prototype (unless its prototype is `null`). If an object doesn't have a particular property or method, JavaScript looks for it in its prototype.

**Example:**

```javascript
const person = {
  greet: () => {
    console.log("hello");
  },
  age: 22,
};

const user = {
  name: "Abhinay",
};

Object.setPrototypeOf(user, person);
console.log(Object.getPrototypeOf(user)); // { age: 22, greet: [Function: greet] }
console.log(user.age); // 22
```

**How does it work?**

- JavaScript checks that `user` doesn't have a `greet` method.
- Then JavaScript checks the prototype of `user`.
- It finds `greet()` inside `person`.
- It executes the method.

This is called prototypal inheritance.

### 2. Understanding the Prototype Chain

JavaScript follows a process called the prototype chain. When you access a property, JavaScript searches in this order:

1. First, it checks the object itself.
2. If the property isn't found, it checks its prototype.
3. If it isn't found there, it checks the prototype's prototype.
4. This continues until the property is found or the chain reaches `null`.

### 3. Difference between `__proto__` and `prototype`

This is a very common JavaScript interview question.

| `__proto__` | `prototype` |
| :--- | :--- |
| Exists on objects through inheritance from `Object.prototype` (as a legacy accessor) | Property of constructor functions |
| Refers to an object's prototype | Used as the prototype for objects created with `new` |
| Used to access an object's prototype | Used to define shared methods and properties |

## 15. What are higher-order functions? Name some array methods that are higher-order functions.

A higher-order function is a function that does at least one of the following:

1. Takes another function as an argument.
2. Returns another function as its result.

In simple words, a function that works with other functions is called a higher-order function.

Higher-order functions are commonly used in JavaScript, especially with array methods.

**Example:**

```javascript
function greet(name) {
  return `Hello ${name}`;
}

function processUser(callback) {
  const result = callback("abhinay");
  console.log(result);
}

processUser(greet); // Hello abhinay
```

**What's happening?**

- `greet` is a function.
- `processUser` accepts another function as an argument.
- `callback` refers to the `greet` function.
- `processUser` calls that function.

Therefore, `processUser` is a higher-order function.

### Array Methods That Are Higher-Order Functions

The most commonly used higher-order array functions are:

- `map()`
- `filter()`
- `reduce()`
- `forEach()`
- `find()`

## 16. What is the difference between `map`, `filter`, `reduce`, and `forEach`?

All four are JavaScript array methods that execute a callback function for each element. The main difference is what they return and what they are used for:

| Method | Purpose | Returns |
| :--- | :--- | :--- |
| `map()` | Transform each element | A new array |
| `filter()` | Select elements that match a condition | A new array |
| `reduce()` | Combine elements into one result | A single accumulated value |
| `forEach()` | Perform an action for each element | `undefined` |

### 1. `map()` - Transform Elements

Use `map()` when you want to change every element and create a new array.

**Example:**

```javascript
const nums = [1, 2, 3, 4];
const result = nums.map((num) => num * 2);
console.log(result);
```

### 2. `filter()` - Select Elements

Use `filter()` when you want only elements that satisfy a condition.

**Example:**

```javascript
const nums = [1, 2, 3, 4, 5, 6];
const result = nums.filter((num) => num % 2 === 0);
console.log(result); // [2, 4, 6]
```

### 3. `reduce()` - Calculate a Single Result

Use `reduce()` when you want to combine all array elements into one value.

**Example:**

```javascript
const nums = [1, 2, 3, 4];
const result = nums.reduce((total, num) => {
  return total + num;
}, 0);
console.log(result); // 10
```

### 4. `forEach()` - Perform an Action

Use `forEach()` when you want to execute some operation for every element without creating a new array.

**Example:**

```javascript
const nums = [1, 2, 3, 4];
nums.forEach((num) => {
  console.log(num);
});
```

**Output:**
```text
1
2
3
4
```

## 17. What is Debouncing? What is Throttling? Where have you used them?

Both debouncing and throttling are JavaScript techniques used to control how frequently a function executes, especially when events happen repeatedly.

For example:
- Typing in a search box
- Scrolling a webpage
- Resizing a browser window
- Clicking a button repeatedly

The main difference is when the function executes.

### 1. Debouncing

Debouncing means executing a function only after a specified amount of time has passed since the last event. If the event happens again before the timer finishes, the timer resets.

**Example: Search Box**

Imagine a user types `JavaScript`. Without debouncing, an API request might happen for every keystroke. With debouncing, the API request happens only after the user stops typing for 500 milliseconds.

**Example:**

```javascript
function debounce(callback, delay) {
  let timer;

  return function (...args) {
    clearTimeout(timer);

    timer = setTimeout(() => {
      callback.apply(this, args);
    }, delay);
  };
}

function search(query) {
  console.log("Searching:", query);
}

const debouncedSearch = debounce(search, 500);

debouncedSearch("JavaScript");
```

**Real-world use cases:**
- Search suggestions while typing.
- Form validation after the user finishes typing.
- Checking username availability.
- Saving text after the user stops editing.

### 2. Throttling

Throttling means executing a function at most once during a specified time interval, even if the event happens many times.

**Example: Scroll Event**

Imagine a user continuously scrolls a webpage. The `scroll` event can fire many times per second. With throttling, we can execute our function at most once every 500 milliseconds.

**Example:**

```javascript
function throttle(callback, delay) {
  let lastTime = 0;

  return function (...args) {
    const now = Date.now();

    if (now - lastTime >= delay) {
      lastTime = now;
      callback.apply(this, args);
    }
  };
}

function handleScroll() {
  console.log("Scroll event handled");
}

const throttledScroll = throttle(handleScroll, 500);

window.addEventListener("scroll", throttledScroll);
```

**Real-world use cases:**
- Handling scroll events.
- Tracking mouse movement.
- Updating window resize calculations.
- Limiting repeated button actions.

### 3. Difference between Debouncing and Throttling

| Feature | Debouncing | Throttling |
| :--- | :--- | :--- |
| Meaning | Runs after events stop | Runs at controlled intervals |
| Execution | After a delay from the last event | At most once per interval |
| Timer | Resets on each event | Doesn't reset on each event |
| Best use | Search input | Scroll events |
| Example delay | 500 ms after typing stops | Once every 500 ms |

**Easy way to remember:**
- Debouncing = Wait until the user stops.
- Throttling = Allow execution only at controlled intervals.

## 18. What is Currying in JavaScript?

Currying is a technique in JavaScript where we convert a function that takes multiple arguments into a sequence of functions, each taking one argument at a time. In simple words, instead of passing all arguments at once, we pass them one by one.

### 1. Normal Function vs Curried Function

**Example:**

```javascript
function abc(a, b, c) {
  return a + b + c;
}

abc(1, 2, 3); // 6
```

**Example:**

```javascript
function add(a) {
  return function (b) {
    return function (c) {
      return a + b + c;
    };
  };
}

console.log(add(1)(2)(3)); // 6
```

### 2. Advantages of Currying

1. **Code reusability:** Create reusable functions with preset arguments.
2. **Avoid repetition:** Don't need to pass the same configuration repeatedly.
3. **Function composition:** Makes it easier to combine smaller functions.
4. **Clean code:** Can make certain operations easier to organize.

**Example:**

```javascript
function calculateTax(taxRate) {
  return function (price) {
    return price + (price * taxRate) / 100;
  };
}

const gst18 = calculateTax(18);
const gst5 = calculateTax(5);

console.log(gst18(1000)); // 1180
console.log(gst5(1000)); // 1050
```

**Summary:** Currying is a JavaScript technique in which a function that accepts multiple arguments is transformed into a sequence of functions, each accepting a single argument. It helps with code reusability, avoiding repetition, and creating specialized functions.

## 19. What is Event Bubbling, Event Capturing, and Event Delegation in JavaScript?

### 1. Event Bubbling

Event bubbling means when an event occurs on a child element, that event travels upward from the child to parent elements.

```html
<div id="parent">
  <div id="child">
    <button id="button">Click Me</button>
  </div>
</div>
```

```javascript
const parent = document.getElementById("parent");
const child = document.getElementById("child");
const button = document.getElementById("button");

parent.addEventListener("click", () => {
  console.log("Parent clicked");
});

child.addEventListener("click", () => {
  console.log("Child clicked");
});

button.addEventListener("click", () => {
  console.log("Button clicked");
});
```

**Output when you click the button:**
```text
Button clicked
Child clicked
Parent clicked
```

Because the event starts at the button and bubbles upward.

### 2. Event Capturing

Event capturing is the opposite of event bubbling. In event capturing, the event travels from the outermost parent down toward the target element.

```javascript
parent.addEventListener("click", () => {
  console.log("Parent clicked");
}, true);

child.addEventListener("click", () => {
  console.log("Child clicked");
}, true);

button.addEventListener("click", () => {
  console.log("Button clicked");
}, true);
```

**Output:**
```text
Parent clicked
Child clicked
Button clicked
```

The third argument `true` enables the capturing phase.

### 3. Event Delegation

Event delegation is a technique where we attach a single event listener to a parent element instead of attaching separate listeners to every child element. It works because of event bubbling.

```html
<ul id="fruits">
  <li>Apple</li>
  <li>Banana</li>
  <li>Mango</li>
  <li>Orange</li>
</ul>
```

Instead of adding a click listener to every `li`, we add one listener to the parent `ul`.

```javascript
const fruits = document.getElementById("fruits");

fruits.addEventListener("click", function (event) {
  if (event.target.tagName === "LI") {
    console.log(event.target.textContent);
  }
});
```

**Output when clicking Banana:**
```text
Banana
```

**How does it work?**

1. User clicks on Banana.
2. The click event occurs on the `li`.
3. The event bubbles up to the parent `ul`.
4. The parent listener catches the event.
5. `event.target` identifies the actual clicked element.

**Advantages of event delegation:**

- Reduces the number of event listeners.
- Can handle dynamically added child elements.
- Makes code easier to maintain.
- Can improve efficiency when handling many elements.

### 4. Difference between All Three

| Feature | Bubbling | Capturing | Delegation |
| :--- | :--- | :--- | :--- |
| Meaning | Event travels upward | Event travels downward | Parent handles child events |
| Direction | Child → Parent | Parent → Child | Usually uses bubbling |
| Purpose | Event propagation | Event propagation | Efficient event handling |
| How to enable | Default for most events | Third argument `true` | Attach listener to parent |

**Summary:** Event bubbling is when an event propagates from the target element to its parent elements. Event capturing is when an event propagates from the outer parent elements toward the target element. Event delegation is a technique where we attach a single event listener to a parent element to handle events from multiple child elements. Event delegation uses event bubbling and is useful for dynamically added elements.

## 20. What are ES Modules vs CommonJS in JavaScript?

Both ES Modules (ESM) and CommonJS (CJS) are module systems in JavaScript. They allow us to split code into separate files and share functions, variables, classes, and objects between files.

### 1. ES Modules (ESM)

ES Modules are the standard JavaScript module system. They use `import` and `export` keywords. There are two main types of exports:

#### a. Named Export

`math.js`
```javascript
export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}
```

`app.js`
```javascript
import { add, subtract } from "./math.js";

console.log(add(1, 2)); // 3
console.log(subtract(2, 1)); // 1
```

#### b. Default Export

`math.js`
```javascript
export default function add(a, b) {
  return a + b;
}
```

`app.js`
```javascript
import add from "./math.js";

console.log(add(1, 2)); // 3
```

- Named exports use curly braces `{}` when importing.
- Default exports don't require curly braces.
- A module can have multiple named exports but only one default export.

### 2. CommonJS (CJS)

CommonJS is a module system traditionally used in Node.js.

It uses:
- `require()` to import.
- `module.exports` or `exports` to export.

`math.js`
```javascript
function add(a, b) {
  return a + b;
}

function subtract(a, b) {
  return a - b;
}

module.exports = {
  add,
  subtract,
};
```

`app.js`
```javascript
const math = require("./math");

console.log(math.add(10, 20)); // 30
console.log(math.subtract(20, 10)); // 10
```

We can destructure the imported functions:

```javascript
const { add, subtract } = require("./math");
```

### 3. Difference between ES Modules and CommonJS

| Feature | ES Modules (ESM) | CommonJS (CJS) |
| :--- | :--- | :--- |
| Import | `import` | `require()` |
| Export | `export` | `module.exports` |
| Loading | Static module structure | Traditionally runtime-based |
| Loading behavior | Supports asynchronous loading | Traditionally synchronous |
| Browser support | Supported natively | Not natively supported by browsers |
| Node.js support | Supported | Supported |
| Tree shaking | Better support | More limited |
| Strict mode | Automatically enabled | Not automatically enabled |

**Summary:** ES Modules and CommonJS are module systems used to organize and share code between JavaScript files. ES Modules use `import` and `export`, whereas CommonJS uses `require()` and `module.exports`. ES Modules are the modern JavaScript standard and support static analysis and tree shaking. CommonJS was traditionally used in Node.js and loads modules synchronously.

## 21. What are Generators and Iterators in JavaScript?

Generators and iterators are JavaScript concepts that allow us to access values one at a time instead of getting all values at once.

### 1. What is an Iterator?

An iterator is an object that allows us to access elements one by one. An iterator must have a `next()` method, which returns an object containing two properties:
- `value`: The current value.
- `done`: Indicates whether iteration has finished.

**Example:**

```javascript
const numbers = [10, 20, 30];

const iterator = numbers[Symbol.iterator]();

console.log(iterator.next());
console.log(iterator.next());
console.log(iterator.next());
console.log(iterator.next());
```

**Output:**
```text
{ value: 10, done: false }
{ value: 20, done: false }
{ value: 30, done: false }
{ value: undefined, done: true }
```

### 2. What is a Generator?

A generator is a special type of function that can pause its execution and resume it later. We create a generator using the `function*` syntax and use the `yield` keyword to pause execution.

**Example:**

```javascript
function* numbers() {
  yield 10;
  yield 20;
  yield 30;
}

const gen = numbers();

console.log(gen.next());
console.log(gen.next());
console.log(gen.next());
console.log(gen.next());
```

**Output:**
```text
{ value: 10, done: false }
{ value: 20, done: false }
{ value: 30, done: false }
{ value: undefined, done: true }
```

**How does a generator work?**

```javascript
function* numbers() {
  console.log("First");
  yield 10;

  console.log("Second");
  yield 20;

  console.log("Third");
  yield 30;
}

const gen = numbers();

console.log(gen.next());
console.log(gen.next());
```

**Output:**
```text
First
{ value: 10, done: false }

Second
{ value: 20, done: false }
```

**Notice something important:**

1. Calling `numbers()` does not execute the function body immediately.
2. The first `next()` starts execution.
3. When JavaScript encounters `yield`, execution pauses.
4. The next `next()` resumes execution from where it paused.

### 3. Difference between Iterators and Generators

| Feature | Iterator | Generator |
| :--- | :--- | :--- |
| Meaning | Object that produces values one by one | Special function that produces values one by one |
| Creation | Usually created manually or through iterable objects | Using `function*` |
| Main method | `next()` | `next()` |
| Pausing execution | Manually implemented | Automatically pauses at `yield` |
| Complexity | Can require more code | Usually simpler |

**Summary:** An iterator is an object that implements the iterator protocol using a `next()` method. It returns an object containing `value` and `done` properties. A generator is a special function declared using `function*` that can pause and resume execution using the `yield` keyword. A generator automatically creates an iterator object, making it easier to implement custom iteration logic.

## 22. What are `Map`, `Set`, `WeakMap`, and `WeakSet`?

### 1. `Map`

A `Map` is a collection of key-value pairs where keys can be of any data type. In a normal JavaScript object, keys are generally strings or symbols. But in a `Map`, keys can be numbers, strings, objects, functions, etc.

**Example:**

```javascript
const map = new Map();

map.set("name", "John");
map.set("age", 25);
map.set(100, "Employee ID");

console.log(map.get("name")); // John
console.log(map.get("age"));  // 25
console.log(map.get(100));    // Employee ID
```

| Method | Purpose |
| :--- | :--- |
| `set(key, value)` | Adds or updates a value |
| `get(key)` | Gets a value |
| `has(key)` | Checks whether a key exists |
| `delete(key)` | Deletes an entry |
| `clear()` | Removes all entries |
| `size` | Returns the number of entries |

`Map` keys are unique.

```javascript
const map = new Map();

map.set(5, "First");
map.set(5, "Second");

console.log(map.get(5)); // Second
console.log(map.size);   // 1
```

When you add the same key again, its value gets updated. It does not create another entry.

### 2. `Set`

A `Set` is a collection of unique values. It does not allow duplicate values.

**Example:**

```javascript
const set = new Set();

set.add(10);
set.add(20);
set.add(30);
set.add(10);

console.log(set);
```

**Output:**
```text
Set(3) { 10, 20, 30 }
```

**Important `Set` methods:**

| Method | Purpose |
| :--- | :--- |
| `add(value)` | Adds a value |
| `has(value)` | Checks whether a value exists |
| `delete(value)` | Deletes a value |
| `clear()` | Removes all values |
| `size` | Returns the number of unique values |

### 3. `WeakMap`

A `WeakMap` is similar to `Map`, but its keys must be objects or non-registered symbols, and it holds object keys weakly. The important concept here is garbage collection. If an object is used as a `WeakMap` key and there are no other strong references to that object, it can be garbage-collected.

**Example:**

```javascript
const weakMap = new WeakMap();

let user = {
  name: "Abhinay",
};

weakMap.set(user, "user information");

console.log(weakMap.get(user)); // user information

user = null;
```

**Here:**
- Initially, `user` refers to an object.
- We use that object as a `WeakMap` key.
- We set `user = null`.
- If no other strong references to that object exist, it becomes eligible for garbage collection.
- Its `WeakMap` entry can then be removed automatically.

We cannot predict exactly when garbage collection happens.

**Important `WeakMap` methods:**

| Method | Available? |
| :--- | :--- |
| `set()` | Yes |
| `get()` | Yes |
| `has()` | Yes |
| `delete()` | Yes |
| `size` | No |
| `clear()` | No |
| Iteration | No |

**Why doesn't `WeakMap` have `size` or iteration?**

Because entries can disappear automatically during garbage collection, JavaScript does not expose a stable list of `WeakMap` entries.

It can be used for storing caching information related to objects.

### 4. `WeakSet`

A `WeakSet` is similar to `Set`, but it stores only objects (and non-registered symbols) as weakly held values. It does not allow primitive values such as strings or numbers.

**Example:**

```javascript
const weakSet = new WeakSet();

let user1 = {
  name: "Abhinay",
};
const user2 = {
  name: "Abhi",
};

weakSet.add(user1);
weakSet.add(user2);

console.log(weakSet.has(user1)); // true

user1 = null;
```

If no other strong reference to the original `user1` object exists, it becomes eligible for garbage collection.

**Important `WeakSet` methods:**

| Method | Available? |
| :--- | :--- |
| `add()` | Yes |
| `has()` | Yes |
| `delete()` | Yes |
| `size` | No |
| `clear()` | No |
| Iteration | No |

It can be used for keeping track of visited objects.

## 23. What is Memoization in JavaScript?

Memoization is an optimization technique in which we store the results of expensive function calls and reuse those results when the same inputs occur again.

In simple words, instead of calculating the same result again and again, we save the previous result and use it when needed.

### 1. Without Memoization

Consider this function:

```javascript
function square(num) {
  console.log("calculating...");
  return num * num;
}

console.log(square(5));
console.log(square(5));
console.log(square(5));
```

**Output:**
```text
calculating...
25
calculating...
25
calculating...
25
```

Here, JavaScript calculates `5 * 5` every time, even though the input is the same.

### 2. With Memoization

Now let's optimize the function using memoization.

```javascript
function memoizeSquare() {
  let cache = {};

  return function (num) {
    if (num in cache) {
      console.log("Fetching from cache...");
      return cache[num];
    }

    console.log("Calculating...");
    const result = num * num;

    cache[num] = result;
    return result;
  };
}

const square = memoizeSquare();

console.log(square(5));
console.log(square(5));
console.log(square(5));
```

**Output:**
```text
Calculating...
25
Fetching from cache...
25
Fetching from cache...
25
```

**Notice the difference:**

- **First call:** It calculates the result and stores it in the cache.
- **Second call:** It gets the result from the cache.
- **Third call:** It also gets the result from the cache.

It is used for expensive calls to avoid repeating complex calculations for the same input.

**Summary:** Memoization is a JavaScript optimization technique where we store the results of previously executed function calls in a cache. When the same function is called again with the same input, we return the cached result instead of performing the calculation again. It improves performance, especially for expensive calculations and recursive functions.

## 24. How does Garbage Collection work in JavaScript?

Garbage Collection (GC) is an automatic memory management process in JavaScript. It identifies objects and values that are no longer reachable by your program and frees the memory they occupy.

**In simple words:**

When JavaScript no longer needs something, the garbage collector can clean up its memory automatically.

### 1. Why do we need Garbage Collection?

Whenever we create variables, objects, arrays, and functions, JavaScript uses memory to store them.

**Example:**

```javascript
let user = {
  name: "Abhi",
  age: 22,
};
```

JavaScript allocates memory for this object.

Now suppose:

```javascript
let user = {
  name: "Abhi",
  age: 22,
};

user = null;
```

**What happens?**

- Initially, `user` references the object.
- When we assign `null`, `user` no longer references that object.
- If nothing else references the object, it becomes eligible for garbage collection.
- JavaScript reclaims its memory.

### 2. How does Garbage Collection work?

Modern JavaScript engines primarily use a technique called **mark-and-sweep**. It works in two main steps:

- **Step 1:** The garbage collector starts from known entry points called roots, such as global objects and active execution contexts. It identifies all objects that can be reached from those roots.
- **Step 2:** It identifies objects that were not marked as reachable and reclaims their memory.

### 3. What is a Memory Leak?

A memory leak happens when a program unintentionally keeps references to objects it no longer needs. Because those objects remain reachable, garbage collection cannot reclaim them.

**Common causes include:**

- Unnecessary global variables.
- Event listeners that are never removed.
- Timers that continue running unnecessarily.
- Closures that retain references to large objects.

**Example:**

```javascript
let users = [];

function addUsers() {
  users.push({
    name: "John",
  });
}
```

Every time `addUsers()` runs, another object is added to the array. If the application keeps adding objects without removing ones it no longer needs, memory usage can grow.

### 4. Does JavaScript have manual garbage collection?

No, JavaScript automatically manages memory. We cannot directly tell the garbage collector to delete a particular object, though we can remove unnecessary references. This makes the object eligible for garbage collection if no other references exist.

**Summary:** Garbage collection in JavaScript is an automatic memory management process. JavaScript engines primarily use the mark-and-sweep algorithm. The garbage collector starts from root references, marks all reachable objects, and removes objects that are no longer reachable. This helps prevent unnecessary memory usage. However, memory leaks can still happen when unwanted references are retained.


## 25. What is the difference between `null` and `undefined` in JavaScript?

Both `null` and `undefined` represent the absence of a value, but there is an important difference between them.

- `undefined` means a variable has been declared but hasn't been assigned a value.
- `null` means we intentionally assign an empty value to a variable.

### 1. Difference between `null` and `undefined`

| Feature | `null` | `undefined` |
| :--- | :--- | :--- |
| Meaning | Intentionally empty value | Not assigned |
| Type | `object` (historical JS quirk) | `undefined` |
| Assigned by | Usually developer | Usually JavaScript |
| Default value | Not automatic | Automatic for uninitialized variables |
| Boolean conversion | `false` | `false` |

### 2. Important JavaScript Interview Questions

#### 1. What is the output?

```javascript
console.log(typeof null);
console.log(typeof undefined);
```

**Output:**
```text
object
undefined
```

`typeof null` returning `"object"` is a historical JavaScript bug that was kept for compatibility.

#### 2. What is the difference between `==` and `===` here?

```javascript
console.log(null == undefined);
console.log(null === undefined);
```

**Output:**
```text
true
false
```

- `==` performs type coercion and considers `null` and `undefined` equal to each other.
- `===` checks both type and value, so they are not equal.

**Summary:** `undefined` means a variable has been declared but hasn't been assigned a value, whereas `null` is an intentional assignment that represents the absence of a value. Also, `typeof null` returns `"object"` due to a historical JavaScript quirk, while `typeof undefined` returns `"undefined"`.

## 26. What are template literals and tagged templates in JavaScript?

Both are features of JavaScript that use backticks (`` ` ``) instead of normal single or double quotes.

### 1. What are Template Literals?

Template literals allow us to create strings using backticks and make it easier to:
- Insert variables inside strings.
- Write multiline strings.
- Include expressions inside strings.
- Format strings more easily.

**Normal string vs template literal:**

```javascript
let name = "John";
let age = 25;

let message = "My name is " + name + " and I am " + age + " years old.";

console.log(message);
```

**With template literals:**

```javascript
let name = "abhi";
let age = 22;

let message = `My name is ${name} and I am ${age} years old.`;

console.log(message);
```

**Output:**
```text
My name is abhi and I am 22 years old.
```

### 2. What are Tagged Templates?

Tagged templates are a more advanced feature. They allow us to pass a template literal to a function, which can process or modify the string before returning a result.

**In simple words:**

A tagged template is a template literal processed by a function.

Let's understand with an example:

```javascript
function greeting(strings, name) {
  console.log(strings);
  console.log(name);
}

let user = "abhi";

greeting`Hello ${user}, welcome!`;
```

**Output:**
```text
[ 'Hello ', ', welcome!' ]
abhi
```

**Explanation:**
- `strings` contains the static parts of the template.
- `name` contains the interpolated value.
- The function receives these separately and can process them.

**Practical example of tagged templates:**

```javascript
function uppercase(strings, name) {
  return `${strings[0]}${name.toUpperCase()}${strings[1]}`;
}

let user = "abhi";

let result = uppercase`Hello ${user}, welcome`;
console.log(result);
```

**Output:**
```text
Hello ABHI, welcome
```

**Explanation:**
- `strings[0]` contains `"Hello "`.
- `name` contains `"abhi"`.
- `strings[1]` contains `", welcome"`.
- `toUpperCase()` converts the name to uppercase.

### 3. Difference between Template Literals and Tagged Templates

| Template Literals | Tagged Templates |
| :--- | :--- |
| Create strings using backticks | Process template literals using a function |
| Use `${}` for interpolation | Pass string parts and values to a function |
| Used for string formatting | Used for customized string processing |
| No special function required | Require a tag function |

**Summary:**
- **Template literals:** Template literals are a JavaScript feature that allows us to create strings using backticks. They support variable interpolation using `${}`, multiline strings, and JavaScript expressions.
- **Tagged templates:** Tagged templates allow us to pass template literals to a function. The function receives static string parts and interpolated values separately, allowing us to process or customize the string.
