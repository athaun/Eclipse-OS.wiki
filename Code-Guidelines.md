
##### Table of Contents  
- [Indentation](#indentation)
- [Comments](#comments)
  * [Single line comments](#single-line-comments)
  * [Multi-line comments](#multi-line-comments)
- [Variables](#variables)
  * [Naming](#naming)
  * [Declaration](#declaration)
- [Operators](#operators)
- [Brackets](#brackets)
- [Functions](#functions)
  * [Naming](#naming-1)
  * [Declaration](#declaration-1)
  * [Parameters](#parameters)
- [Objects](#objects)
  * [Naming](#naming-2)
  * [Declaration](#declaration-2)
  * [Parameters](#parameters-1)
  * [Inheritance](#inheritance)

## Indentation
All indenting should be done with 4 spaces. Tab characters are not used for indentation.

This is a [controversial topic](https://softwareengineering.stackexchange.com/questions/57/tabs-versus-spaces-what-is-the-proper-indentation-character-for-everything-in-e) within the JavaScript community, but more than anything, consistency is key.

> Note that if you are using the [Khan Academy Extension](https://github.com/ka-extension/ka-extension-ts) this is done automatically when you press the <kbd>TAB</kbd> key.

## Comments
All comments should be written in a descriptive and concise manner using the [scentence case](https://en.wikipedia.org/wiki/Letter_case#Sentence_case) convention.
### Single line comments
Single line comments can be used as line-by-line documentation by placing the comment above the code it is describing. Comments are to be written with a single space after double slashes (`//`).

Example:
```js
// Prints current time to console
console.log(Date.now());
```
Illegal:
```
console.log(Date.now()); //Print time
```
> Adding comments on the same line as the code can make it difficult to work on it in the future.

### Multi-line comments
Multi-line comments should be placed above the code they are describing and should be used for descriptions that are too complex to be explained in a single line comment. Multi-line comments must be formatted by a line break before and after the comment.

Example:
```js
/*
The Application's run method should not be called more than once.
This can lead to issues with the initialization of the application since the variables will be reset.
This might even cause some applications to break.
*/
Application.prototype.run = function() {
    . . .
};
```

## Variables
### Naming
All variables should be descriptive as to what they are; no obscure abbreviations are to be used. Variables should be written the [camel case](https://en.wikipedia.org/wiki/Camel_case) convention.

Example:
```js
var maxApplicationLoadTime = 2000;
```
> Note that abbreviations like "max" that are used in the language itself are fine.

Illegal:
```
var maxappload = 2000;
```
Exception:
All [constants](https://en.wikipedia.org/wiki/Constant_%28computer_programming%29) are to be written using the [screaming snake case](https://en.wikipedia.org/wiki/Snake_case) convention.
```js
var PROGRAM_ID = 037192838;
```
> Constants should never be changed in the program.
### Declaration
All variables should be initialized as they are declared. Variables should usually be declared outside the `draw` function. A single space should be before the equal symbol (`=`).

Example:
```js
var programState = "loading";
```

## Operators
All [operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_Operators#Operators) should always have a single space before and after them.

Example:
```js
var goldenRatio = 1 + sqrt(5);
goldenRatio *= 0.5;

```
Illegal:
```
var goldenRatio = 1+sqrt( 5 );
goldenRatio = goldenRatio*1/2;
```
Exception:
Incremental and decremental [arithmetic](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_Operators#Arithmetic) operators should not have a space before or after.
```js
counter++;
```
Exception:
[Unary operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_Operators#Unary) should not have a space before or after.
```js
var x = 5;
var y = -x;
```

## Brackets
There should be no space before or after an opening bracket. All closing brackets should have a single space after them.

Example:
```js
if(frameCount >= 1000) {
    . . .
}
```
> `if` statements should be replaced by `switch` statements where possible.

## Functions
### Naming
Like variables function names should be descriptive as to what they are; no obscure abbreviations are to be used. All functions should be written in the [camel case](https://en.wikipedia.org/wiki/Camel_case) convention.

Example:
```js
var formattedTime = function() {
    return hour() + ":" + minute() + ":" + second();
};
```
### Declaration
All functions should be declared outside of the `draw` function. It is encouraged to have a description comment before the function if necessary.

Example:
```js
/*
To be used for printing important information to the console. Returns text with spaces in front of each sentence to compensate for the length.

Input:

"WARNING\n
Framerate is critically low."

Output:

"           WARNING\n
Framerate is critically low"

*/
var centeredText = function(string) {
    . . .
};
```
### Parameters
Parameters should be separated by a single comma (`,`) and a single space (` `), both when declaring and calling a function. Parameter names should be written in the [camel case](https://en.wikipedia.org/wiki/Camel_case) convention.

Example:
```js
var shellSort = function(array, shrinkFactor) {
    . . .
}
shellSort([2, 5, 3, 1], 1.2);
```

## Objects
>Note that objects are used as classes due to ES6 not being supported by Khan Academy.

Objects should be used for functions that will be called multiple times or different versions of the function will be used throughout the program.

For example: buttons, windows, users and files.

### Naming
All objects names should be short and written in the [pascal case]([https://en.wikipedia.org/wiki/Camel_case](https://en.wikipedia.org/wiki/Camel_case)) convention.

Example:
```js
var MyClass = function() {
	. . .
};
```
Object method names should use the [function naming](#naming-1) rules.
### Declaration
All objects should be declared outside of the `draw` function. It is encouraged to have a description comment before the object if necessary. All methods of the class should be declared right after the class declaration.

Example:
```js
/*
The `App` object is to be used when drawing scenes or running code in the background.

Usage:

	var myApp = new App(. . .);
	draw = function() {
		myApp.draw();
	};

*/
var App = function(code) {
	. . .
};
App.prototype.draw = function() {
	. . .
};
```
If an object has multiple methods they should be declared inside a prototype object array.

Example:
```js
MyClass.prototype {
	load: function() {
		. . .
	}.
	draw: function() {
		. . .
	}
};
```
### Parameters
Object parameters should use the [function parameter](#parameters) rules.
### Inheritance
[Object inheritance]([https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Inheritance](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Inheritance)) should be utilized when multiple objects have similar methods or keys.

Example:
```js
var SuperClass = function() {
	. . . 
};
var SubClass = function() {
	SuperClass.call(this);
	. . .
};
```

***

Refer to the [Google Javascript Style Guide](https://google.github.io/styleguide/javascriptguide.xml) for more in-depth Javascript guidelines.