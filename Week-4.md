# Week 4
## Prototyping
Prototypes are methods given with objects. Every function has a prototype property added to it when it's created, this is an object where methods are attached in the object. Prototypes can be found in the console when you call out an object, open it's properties and see a folder called __proto__. This is where the methods are stored. Methods can also be added to the prototypes.
```js
function Person(first, last, age, eyecolor) {
  this.firstName = first;
  this.lastName = last;
  this.age = age;
  this.eyeColor = eyecolor;
}
```

## Hoisting
Hoisting is a concept in Javascript that talks about Javascript helping you out a bit. For example, You can type
```js
start();

function start() {
  console.log('I still work ;D');
}
```
This code isn't quite right, since you're calling a function that doesn't exist yet. Javascript will automatically make it
```js
function start() {
  console.log('I still work ;D');
}

start();
```

## Higher-order functions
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

## Closures
Closure is a concept in Javascript that talks about what works where. For example, everything written in the global scope or window can be used everywhere. However, things that are written in a function scope can not be used everywhere. Look for example at this code:
```js
const globalScope = 'This works everywhere!';

var start = function() {
  const functionScope = 'Dit werkt niet in de globalscope, wel in de function scope';
  console.log(globalScope);
}

console.log(functionScope);
start();

// this outputs: 'This works everywhere!' and undefined
```