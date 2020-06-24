# Week 6
## Recursion
In Javascript, there is a thing called recursion. They occur in (for example) recursive functions, which means they sort of loop over each other. I've watched [this video](https://www.youtube.com/watch?v=vLhHyGTkjCs) about recusion and it's quite clear now.
```js
const factorial = (n) => {
    if (n == 1) {
      return 1;
    } else {
        return n * factorial(n-1);
    }
}
const answer = factorial(3);
```
For example, we pick this code from the video. Good to know beforehand: a factorial number 3 means 3*2*1=6. To demonstrate this we got the code above. The 3 will go through the function and come out as 2, because 2 == 1 comes out as false. Now it will go through again as 2 and again comes out as false, so it becomes one. The one makes true for the first time so it will return one. The fact that the function is used multiple times but does have a stop in the end is called recursion.

## Execution context
Execution context is a concept in javascript that's about the enviroment space you're working in. When you're working in javascript, you can say it runs a command like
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

## Using CSS custom properties
To make my application more customizable I decided to use custom properties. This is how it works. First, you want to declare your variables.
```css
:root {
  --text-color: yellow;
}
```
After this you can call for this variable by typing the code below. You can also add a fallback color.
```css
h1.title {
    color: var(--text-color, orange);
}
```
Note that this doesn't work on Internet Explorer, so a fallback is a good idea.

[Bron](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)

## Add a tab icon
Since im already learning a lot of new things, I was also wondering how to implement a tab icon. Suprisingly this is the most easiest thing I've ever done in code. In the code below you can see I'm using the link element and I'm adding a href to the path of the image.
```html
<head>
    <link rel="shortcut icon" type="image/png" href="images/heart.svg">
    <title>Cherish</title>
</head>
```