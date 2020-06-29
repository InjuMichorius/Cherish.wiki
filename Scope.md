A scope defines to what variables you have access to. In Javascript there are two kinds of scope.
* Global scope: When code is not in a function or in curly brackets it is in the global scope. If you created a variable in global scope you can use that variable anywhere in your code even in functions. This is possible because of [closures](https://github.com/InjuMichorius/Cherish/wiki/Closures)).
```js
Const name = "Inju"

function greeting(){
    console.log("Hallo " + name)
}

greeting()
```
* Local scope: When code is in a function or in between curly brackets it is in local scope. If you created a variable in local scope it can only be used in a specific part of your code. That's why sometimes these variables are referred to as local variables.
```js
function greeting(){
    const name = "Inju"
    console.log("Hallo " + name)
}

greeting()
```

## Bronnen
* css tricks. (2019, 12 december). javascript scope closures. https://css-tricks.com/javascript-scope-closures/
* JavaScript Scope. (2019, 1 februari). w3schools. https://www.w3schools.com/js/js_scope.asp
* Pavlutin, D. (2020, 24 april). JavaScript Scope Explained in Simple Words. Dmitri Pavlutin Blog. https://dmitripavlutin.com/javascript-scope/