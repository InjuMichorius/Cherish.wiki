A higher-order function is a function that either accepts a function as an argument or returns a function. The easiest example of a function that accepts a function as an argument is
```js
document.addEventListener("click", start);

var function start() {
  alert("Thanks for clicking");
}
```
However, a function that returns a function looks like this
```js
function createMultiplier(multiplier) {
    return function(x) {
        return x * multiplier
    }
}

let doubleMe = createMultiplier(2)
let tripleMe = createMultiplier(3)
let quadrupleMe = createMultiplier(4)

console.log(doubleMe(10))
```
This is very usefull if you've got a function that is used multiple times but slightly different. This way you don't have to write the function all over again.

## Bronnen
* Cosset, D. (2019, 16 februari). Higher-order functions in Javascript. DEV Community. https://dev.to/damcosset/higher-order-functions-in-javascript-4j8b
* Elliott, E. (2019, 10 januari). Higher Order Functions (Composing Software) - JavaScript Scene. Medium. https://medium.com/javascript-scene/higher-order-functions-composing-software-5365cf2cbe99
* Higher-Order Functions :: Eloquent JavaScript. (2016, 1 januari). Eloquent JavaScript. https://eloquentjavascript.net/05_higher_order.html