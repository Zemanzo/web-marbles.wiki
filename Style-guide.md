# JavaScript
ES2018

## ESlint
Use it, it will help you greatly.

## General
* Tabs for indentation.
* Double quotes for strings. `"Can't handle the foo"`
* Use template strings `` `string ${value}` `` instead of concatenating such as `"string " + value`.
* Add spaces around operators. `let newvalue = 1 + 1 * value / arr[0] + (7 * 455);`
* When using multiple brackets, add spaces and consider using newlines. `Math.sin( ( Math.PI / 180 ) * rad )`
* Use `let` and `const`, avoid using `var`.
* Files end with a trailing newline.

## Naming conventions
Use short yet readable names. If there is a common abbreviation that you want to use, you are allowed to use it. Don't use abbreviations which need a context to be understood properly.

* For variables and function names, use **camelCase**.
* For constructors, use **TitleCase**.
* For files and folders, use **lowercase-and-hyphens**.

## Objects
* Use object literals over `new Object()`.
* Prevent adding properties outside of the literal/constructor whenever possible. Define the methods on the prototype.

## Code blocks
* Code block curly brackets are preceded by a space.
> ```js
> function myFunction() {
>     if (foo) {
>         ...
>    }
> }
> ```
* The last closing bracket before other code is followed by an empty newline.
> ```js
> function myFunction() {
>     ...
> }
> 
> foo = bar;
> ...
> ```
* For a comparative assignment, ternary operators are preferred `let foo = bool ? 'Yes' : 'No';`.
* Multi-line ternary operators are also allowed.
> ```js
> let foo = bool
>     ? 'Yes'
>     : 'No';
> ```
* For single line `if`s, keep them in a single line `if(bool) myFunction();`.
* For `if else` constructions, keep `else` on the same line as the closing bracket of the corresponding `if`.
> ```js
> if (foo) {
>     ...
> } else if (bar) {
>     ...
> } else {
>     ...
> }
* Consecutive function execution is encouraged to have a single function per line.
> ```js
> myPromise = myFunction.then(...)
>     .then(...)
>     .catch(...)
>     .finally(...);
> ```

## Asynchronous code
* Promises and async/await functions are preferred over callbacks.

# CSS
* **Don't you dare to ever use** `!imporant`**.**
* Add a space after the property key. `color: white;`
* For single property selectors, single line is allowed but do add spaces around the brackets. `a:visited { color: purple; }`
* For multiple properties, add them on a new line per property, and add an empty newline at the end of the block.
> ```css
> .vaporwave {
>     color: pink;
>     background-color: lightblue;
>     font-family: "Times New Roman";
> }
> 
> #marble {
>     ...
> ```
* Shorthand properties are allowed.
* Indenting related CSS is encouraged.
> ```css
> .vaporwave {
>     ...
> }
> 
>     .vaporwave:hover {
>         ...
>     }
> 
>     .vaporwave i {
>         ...
>     }
> 
>         .vaporwave i:hover {
>             ...
>         }
> 
> #marble {
>     ...
> ```
* Multiple selectors should be on multiple lines (1 each)
> ```css
> .vaporwave h1,
> .vaporwave h2,
> #marble:active {
>    ...
> }