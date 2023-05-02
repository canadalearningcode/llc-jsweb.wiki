## Part I

### Exercise 0
```js
console.log('some message');
```

### Exercise 1
```js
document.querySelector('someSelector');
```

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



## Part II
_Full exercise listing coming soon_

### Exercise 6
_Pre-made CSS classes: `is-collapsible`, `collapsible`._

### Exercise 7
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
