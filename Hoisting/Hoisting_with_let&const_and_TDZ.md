## **7b. Hoisting (`let` & `const` — Temporal Dead Zone)**

JavaScript **hoists `let` and `const` declarations to the top** of their block scope too, **but does not initialize them** with `undefined`.

Until execution reaches the declaration line, the variable sits in the **Temporal Dead Zone (TDZ)**, so accessing it early throws a `ReferenceError`.

### **Example:**

```js
console.log(b); // ReferenceError: Cannot access 'b' before initialization
let b = 20;

```

Internally JavaScript behaves more like:

```js
// b exists in scope (TDZ starts) -> accessing it throws ReferenceError
console.log(b);
// TDZ ends here when initialized
let b = 20;

```

### **Common mistake:**

Students think `let` and `const` are "not hoisted at all," which fails on shadowed variables (e.g., an outer `var x` still triggers a `ReferenceError` inside a block with `let x`).

### **Activity Time**

1. Predict the output:

```js
let city = "Ahmedabad";
{
    console.log(city);
    let city = "Surat";
}

```

2. Predict the output:

```js
const pi = 3.14;
console.log(pi);

```

3. Why does `console.log(b)` throw a `ReferenceError` instead of printing `undefined` when `let b = 20` is written later?

## **7c. Temporal Dead Zone (TDZ)**

The **Temporal Dead Zone (TDZ)** is the period between entering a scope (when `let` or `const` declarations are hoisted) and reaching the line where the variable is initialized.

Accessing a variable inside its TDZ throws a `ReferenceError`.

### **Example:**

```js
{
    // TDZ for x starts here
    console.log(x); // ReferenceError: Cannot access 'x' before initialization
    let x = 5;      // TDZ for x ends here
}

```

Internally JavaScript behaves like:

```js
// Scope is created; binding `x` exists in an "uninitialized" state
// Reading or writing `x` here -> ReferenceError
// Initialization runs -> `x` becomes 5 and is safe to use

```

### **Common mistake:**

Students assume TDZ is a **time delay** (like `setTimeout`), when it is actually **position/execution-order based**—even a function defined before `let x` can hit the TDZ if called before `let x` is initialized:

```js
function showX() {
    console.log(x);
}

let x = 10;
showX(); // 10 (safe: called after initialization)

```

### **Activity Time**

1. Predict the output:

```js
function test() {
    console.log(a);
}
let a = 1;
test();

```

2. Predict the output:

```js
let y = "outer";
{
    y = "inner";
    let y = "block";
}

```

3. Does `typeof z` avoid the TDZ when `const z = 10` is declared later in the same scope? Why?
