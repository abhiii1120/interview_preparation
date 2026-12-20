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
