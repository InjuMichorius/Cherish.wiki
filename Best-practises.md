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