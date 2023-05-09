## Exercise 0
### Instructions
_Note:_ __JavaScript normally loads and runs when a web page loads.__ All of our JavaScript code will go in 👉 `script.js` 👈, a file that has already been setup to load when our project loads.
In your code editor, re-open script.js if you closed it. Starting on a new/blank line below the code that's already written:
1. __Use the `console` object's `log()` method, `console.log("...")`,__ to log the message `"Hello world!"`.
1. __Open the console at the bottom of the preview pane__ and verify that your message was logged.
1. __Modify your code__ from step 1 to log a new message of your choosing!
```js
console.log('some message');
```

## Exercise 1
```js
document.querySelector('someSelector');
```
_For this exercise, you will use `console.log()` and `document.querySelector()`☝ to select specific DOM elements and read their properties._
1. Select the `main` element. What is the value of its `childElementCount` property?
1. Select an element with the `dark` class. What is the value of its `id` property?
1. Select a `p` (paragraph) element that's inside an element with ID `relaxing-images`. What is the value of its `innerText` property?

<details>
<summary>Hint(s)</summary>
Selector hints:
* Class selector: `.`<sub>dot</sub>`className`
* Element selector: `#`<sub>hash</sub>`elementId`
</details>

## Exercise 2
_Pre-made CSS classes to use: `picked`, `hidden`, `fun`._
```js
document.querySelector('someSelector').classList;
```

An element's `classList` property contains a list of its classes.
* `add('classToAdd')`— adds `classToAdd` to the `classList`. If it is already there, nothing happens
* `remove('classToRemove')`— removes `classToRemove` from the `classList`. If it isn't there, nothing happens.
* `toggle('classToToggle')`— if `classToToggle` is in the `classList`, it is removed; if `classToToggle` isn't there, it is added.

```js
document.querySelector('someSelector').classList.add('classToAdd');
document.querySelector('someSelector').classList.remove('classToRemove');
document.querySelector('someSelector').classList.toggle('classToToggle');
```

## Exercise 3
_Pre-made CSS classes to use: `hidden`, `transparent`, `fun`._
* Variables are created (_declared_) using the `let` keyword, followed by another word which beocmes the variable's name.
* Variables are start with an `undefined` value and are assigned values using the assignment operator, `=`.
* Using a single statement to both declare a variable and assign it a value is called _initializing_:
```js
let newVariable = valueOfVariable;
```

## Exercise 4
An _array_ is an ordered collection of data. A `NodeList` isn't an array, but it behaves similarly enough for our purposes.
* `document.querySelectorAll('someSelector')`
* `myArray[index]`— retrieves an element from `myArray` in the position specified specified by `index` inside the square brackets (`[]`)

## Exercise 5
_Pre-made CSS classes: `message`, `reveal`._

`for` loop syntax to loop through an array or list (e.g., `myArray`):
```js
for (let index = 0; index < myArray.length; index = index + 1) {
 // code to repeat
}
```
In this exercise, we will use a `for` loop to reveal a __HIDDEN MESSAGE__ on this web page! _First, comment out any code from previous exercises._ __Now:__
1. The words of the __HIDDEN MESSAGE__ are spread through the page's `section` elements, but they __all__ have the `message` class.
1. Use `let` to declare a variable named `words`. 
1. Assign `words` the result of a `querySelectorAll()` that would match all the hidden words.
1. Using a `for` loop, `add()` the reveal class to each element in your `words` variable.
1. _Read the HIDDEN MESSAGE! : )_