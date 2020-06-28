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

## Bronnen
* Closures. (2020, 23 juni). MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
* Closures in Javascript for beginners. (2013, 4 april). CodinGame. https://www.codingame.com/playgrounds/6516/closures-in-javascript-for-beginners
* Elliott, E. (2019, 19 december). Master the JavaScript Interview: What is a Closure? Medium. https://medium.com/javascript-scene/master-the-javascript-interview-what-is-a-closure-b2f0d2152b36
* JavaScript Function Closures. (2018, 6 januari). w3schools. https://www.w3schools.com/js/js_function_closures.asp