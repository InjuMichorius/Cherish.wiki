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