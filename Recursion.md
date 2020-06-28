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

## Bronnen
* Green, D. M. (2016, 4 maart). Recursion in Functional JavaScript — SitePoint. sitepoint. https://www.sitepoint.com/recursion-functional-javascript/
* JavaScript Recursive Function By Example. (2020, 25 april). JavaScript Tutorial. https://www.javascripttutorial.net/javascript-recursive-function/
* Kantor, I. (2019, 1 december). Recursion and stack. javascript.info. https://javascript.info/recursion