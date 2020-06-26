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