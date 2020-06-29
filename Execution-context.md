The execution context is the enviroment in which the Javascript code is executed. When you're working in javascript, you can say it runs a command like
```js
let window = new window();

console.log(window); //these commands both give the same output
console.log(this);
```
We call this the global scope. The global scope can be divided in 3 'call stacks'. The This binding, variable environment and lexical environment. The lexical enviroment consists of 3 enviroments.

1. {this here}Block scope
2. Global scope <script>this here</script>
3. Function scope: function test() {this here}

Variable environment is a place where you create your variable. However the This keyword keyword can be refering to different execution contexts in different scopes. It's not always refering to the scope it is in.

The global scope is the first layer in javascript. The next layer is called the function scope.The function scope also has 3 call stacks which are the same exept for the this keyword. If the function looks like this code this equals the scope the function is in, so window/global scope.
```js
<script>
      function Fa() {this.x = 1}
      Fa();
      window.x; //1
</script>
```
### This
This refers to the object that is executing the current function. So when a function is a method (a function in an object) this refers to the object. When this is in a function that is global scoped this refers to the window of the browser
```js
function showingThis(){
    console.log(this)
}

showingThis();  

// The console will show 'Window'
```
```js
const showingThisObject = {
    car: "red",
    showThis(){
        console.log(this)
    }
}

showingThisObject.showThis();

// the console.log will show the object
```

## Bronnen
* 302 Found. (2018, 3 december). codeburst. https://codeburst.io/js-demystified-04-execution-context-97dea52c8ac6
* freeCodeCamp.org. (2018, 22 november). JavaScript Foundations: Execution Context and Call Stack. YouTube. https://www.youtube.com/watch?v=jTGb4t31vCY
* this. (2020, 2 juni). MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this
* Understanding JavaScript Execution Context By Examples. (2020, 30 januari). JavaScript Tutorial. https://www.javascripttutorial.net/javascript-execution-context/