Prototypes are methods given with objects. Every function has a prototype property added to it when it's created, this is an object where methods are attached in the object. Prototypes can be found in the console when you call out an object, open it's properties and see a folder called __proto__. This is where the methods are stored. Methods can also be added to the prototypes.
```js
function Person(first, last, age, eyecolor) {
  this.firstName = first;
  this.lastName = last;
  this.age = age;
  this.eyeColor = eyecolor;
}
```

## Bronnen
* JavaScript Prototypes. (2019, 6 juli). w3schools. https://www.w3schools.com/js/js_object_prototypes.asp
* Object.prototype. (2019, 23 maart). MDN-webdocumenten. https://developer.mozilla.org/nl/docs/Web/JavaScript/Reference/Global_Objects/Object/prototype
* McGinnis, T. (2018, 4 oktober). A Beginner’s Guide to JavaScript’s Prototype - UI.dev. UI. https://ui.dev/beginners-guide-to-javascript-prototype/