Hoisting is Javascripts default behavior for moving all declarations on the top of the current scope. Javascript has two phases it goes trough:

* **Creation phase** During this phase Javascript reads your code and makes memory for the variables and functions in your code.
* **Execution phase** In this phase Javascript executes the code.

However in the creation phase Javascript will actually not save the assignment you give the variable. It will make memory ready for the variable but not his assignment. The variable will get his assignment later in the Execution phase. This means if you use the variable before you assigned it this will cause trouble in your code. A developer that doesn't understand hoisting will cause programs to bug out. To avoid bugs, always declare all variables at the beginning of every scope. Since this is how JavaScript interprets the code, it is always a good rule.
```js
start();

function start() {
  console.log('I still work ;D');
}
```
This code isn't quite right, since you're calling a function that doesn't exist yet. Javascript will automatically make it (but so should you!)
```js
function start() {
  console.log('I still work ;D');
}

start();
```

## Bronnen
* Hoisting. (2019, 23 maart). MDN-webdocumenten. https://developer.mozilla.org/nl/docs/Glossary/Hoisting
* JavaScript | Hoisting. (2020, 8 januari). GeeksforGeeks. https://www.geeksforgeeks.org/javascript-hoisting/
* JavaScript Hoisting. (2020, 8 augustus). w3schools. https://www.w3schools.com/js/js_hoisting.asp
