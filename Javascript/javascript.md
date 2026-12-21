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
    console.log('hello this hoisting works');
}
```

**Example: Function expression**
```javascript
test();

const test = function () {
    console.log('hello this cant be hoisted as it is hoisted as const variables first');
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

## 6. What are the different ways this is determind?

In Javascript, this refers to the execution context of the function. it's value depend on how the function is called.
there are 5 important ways in which javascript determines the value of the this.
 ### 1.Global Context(default binding)
 when this is used outside the function, it is in the global scope.
 for eg, console.log(this)
 if we use this in browser in non-strict mode , it refers to the global window object.
 in strict mode it refers to undefined.

**Example:**
```javascript
console.log(this);
```

 ### 2.Implicit Binding (object method)
 when a function is called as a method of an object, this refers to the object immediately before the dot.
 **Example:**
 ```javascript
 const user = {
    name:'abhinay',
    greet : function()  {
        console.log(this.name)
    }
};
user.greet()
 ```

 ### 3.Explicit Binding(call,apply,bind)
 We can manually decide what this should refer to using three methods.
a.call()
Calls a function immediately and passes arguments individually.
**Example:**
```javascript
function greet(city){
    console.log(this.name + " from " + city)
}

const user = {
    name:'abhinay'
}

greet.call(user,'Navi mumbai'); // abhinay from Navi mumbai
```
b.apply()
Works like call() but arguments are passed as an array.

**Example:**
```javascript
function greet(city,country){
    console.log(this.name + " from " + city + " " + country)
}

const user = {
    name:'abhinay'
}

greet.apply(user,['Navi mumbai','india']); // abhinay from Navi mumbai
```

