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