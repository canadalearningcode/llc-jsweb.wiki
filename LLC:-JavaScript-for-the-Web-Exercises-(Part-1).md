## Part I

### Exercise 0
_Note:_ __JavaScript normally loads and runs when a web page loads.__ All of our JavaScript code will go in 👉 `script.js` 👈, a file that has already been setup to load when our project loads.
In your code editor, re-open script.js if you closed it. Starting on a new/blank line below the code that's already written:
1. __Use the `console` object's `log()` method, `console.log("...")`,__ to log the message `"Hello world!"`.
1. __Open the console at the bottom of the preview pane__ and verify that your message was logged.
1. __Modify your code__ from step 1 to log a new message of your choosing!
```js
console.log('some message');
```

### Exercise 1
```js
document.querySelector('someSelector');
```
_For this exercise, you will use `console.log()` and `document.querySelector()`☝ to select specific DOM elements and read their properties._
1. Select the `main` element. What is the value of its `childElementCount` property?
1. Select an element with the `dark` class. What is the value of its `id` property?
1. Select a `p` (paragraph) element that's inside an element with ID `relaxing-images`. What is the value of its `innerText` property?

Selector hints:
* Class selector: `.`<sub>dot</sub>`className`
* Element selector: `#`<sub>hash</sub>`elementId`

### Exercise 2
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

### Exercise 3
_Pre-made CSS classes to use: `hidden`, `transparent`, `fun`._
* Variables are created (_declared_) using the `let` keyword, followed by another word which beocmes the variable's name.
* Variables are start with an `undefined` value and are assigned values using the assignment operator, `=`.
* Using a single statement to both declare a variable and assign it a value is called _initializing_:
```js
let newVariable = valueOfVariable;
```

### Exercise 4
An _array_ is an ordered collection of data. A `NodeList` isn't an array, but it behaves similarly enough for our purposes.
* `document.querySelectorAll('someSelector')`
* `myArray[index]`— retrieves an element from `myArray` in the position specified specified by `index` inside the square brackets (`[]`)

### Exercise 5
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



## Part II

### Exercise 6
_Pre-made CSS classes: `is-collapsible`, `collapsible`._
```js
 for (initialization; condition; afterthought) { ... }
```
This webpage has a number of `section` elements that have been marked with the class `is-collapsible` to signal that they are compatible with this behaviour.
In this exercise, we will use a `for` loop to prepare our webpage for having `collapsible` `section` elements.
1. _Open your `script.js` file and comment out any code from previous exercises._ We will be building on our new JavaScript code.
1. __Select _all_ elements__ with the `is-collapsible` class, store the result in a variable, and use a `for` loop to `add()` the `collapsible` class to each selected element.

### Exercise 7
For `section` elements that are `collapsible`, whether or not they are open or closed is based on the presence (or absence) of the `open` class on the __`section` element's `header` element__. 
In this exercise, we will use event listeners to create usable buttons for the `collapsible` `section` elements. __Your task is as follows:__

1. Create a callback function for `addEventListener()` that will `toggle()` the `open` class on the `currentTarget` of the event it is provided (e.g., `event.currentTarget`).
1. Select all `header` elements that are descendant of elements with the `collapsible` class and store them in a variable. _Hint:__ _Descendant selectors follow the pattern `.className elementName`_
1. Add a `'click'` event listener to each of these elements, providing the callback function you created above as the listener function.

Hints:

* Listeners are added to elements using the `addEventListener()` method of an element. For a mouse click listener (a `click` event), this typically looks like:
```js
someElement.addEventListener('click', listenerFunctionName)
```
* `listenerFunctionName`— the name of the function that gets run when the specified event is detected (called a _callback function_).
* Function creation:
```js
function functionName (parameterA, parameterB, ...){
 // function code
}
```
* `function`— JavaScript's keyword for declaring functions.
* `functionName`— the name of the function that's being created; used to run (_call_) the function.
* `(parameterA, ....)`— information that the function needs to run properly.
* `{ function code }`— code to run when the function is called.

### Exercise 8
The `section` that contains the elements needed for next exercise's image slideshow is currently hidden. To prepare your webpage for the next exercise, and as a review of some of the things we've covered, __your task is as follows:__
* Select the element with ID `'relaxing-images'` and `remove()` the `hidden` class from it. This element contains everything needed for the slideshow feature.
_That's it for this exercise!_

### Exercise 9
The slide show's initial state should display the element with the first image and hide all other elements. _To get the slideshow ready for use, **your task is as follows:**_
1. Inside this section, the slideshow images are each a list item (`li`) element, they are all contained in an element with the `carousel-list` class. 
1. Create a variable named `imgs` to save this collection.
1. Then, except for the first, hide each element using the `hidden` class.

_Hint: the selector: `'.carousel-list li'` matches the appropriate list item elements for the slideshow!_

### Exercise 10

_Building on your code from Exercise 9:_
1. Add a `'click'` event listener to `.carousel-list` that uses a callback function named `goToNextSibling`.
1. Create a variable, `currentImg`, and store the first slideshow list item element in it.
1. Then, create the function `goToNextSibling` which:
   * Hides `currentImg` using the `hidden` class.
   * `remove()`s the `hidden` class from the `nextElementSibling` of `currentImg`.
   * Updates (reassigns) `currentImg` to its `nextElementSibling`.

_If need be, use the code scaffold below to get started:_
```js
let imgs = document.querySelectorAll('.carousel-list li');
// ...rest of exercise 6 code here...

let currentImg = imgs[0]
function goToNextSibling(event) { 
  // ...your click listener code goes here...
};
document.querySelector('.carousel-list').addEventListener('click', goToNextSibling);
```



