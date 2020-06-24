# Week 2
## Best practises
**html**
* It is important to have an alt attribute for validation and accessibility reasons. The alt attribute provides context to screen readers.
* Don't use a DIV element if it is not required. This way the html page has more semantic meaning.
* Do not mix css and javascript with html. Keep the files separate.

**CSS**
* Don't use display: none, rather use width: 0 and opacity 0 for validation and accessibility reasons.
* Do not use camelCase to name classes or id's. Use dashes instead (camel-case).
* Use comments in your style file, so other people can read your code easily and edit it.

**Javascript**
* A function should only have one thing to do, this concept is called pure functions.
* Call every function in the begin of the file, so other people can immediatly see what functions are being used.
* Use camelCase to name certain things. Also, you can seperate multiple Javascript files (by using required) so the file becomes more readable.

## Workload

| Html | Css | Javascript | wiki |
| --- | --- | --- | --- |
| 16 hours | 16 hours | 60 hours | 8 hours |
## Codeplan

![csshtml](https://user-images.githubusercontent.com/55750126/75244255-c434e580-57cb-11ea-9734-81d9214fc8de.jpg)

On the left you can see my design without css. Progressive enhancement means every device can use it, even when it has no css. When you add css to my design, the page remains the same, and the fieldsets slide in. This is more user friendly, since the user doesn't need to swipe all the way down. It also uses progressive disclosure, because you don't overload the user with too much information at once.

![js](https://user-images.githubusercontent.com/55750126/75244257-c4cd7c00-57cb-11ea-9e3b-6d4e6f9d4b7d.jpg)

When I add Javascript, a progress bar appears. I do this so the user knows how far he is in the progress. Javascript also makes it possible to sign up or create an account.