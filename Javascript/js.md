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

A closure is a function that remembers and has access to variables of the outer function even after outer function is finished executing.

**Example:**
```javascript
function test(){
    let a = 10;

    return () => {
        a++;
        console.log(a);
    }
}

let increment = test()
increment()
increment()
```
