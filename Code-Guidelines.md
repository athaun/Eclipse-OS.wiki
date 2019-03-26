# Comments
### Single line comments
All single line comments must be concise and accurate. Single line comments can be used as line-by-line documentation by placing the comment above the code it is describing. Comments are to be written with a single space after double slashes (`//`).

Example:
```js
// Prints current time to console
console.log(Date.now());
```
Illegal:
```js
console.log(Date.now()); //Print time
```
> 

### Multiline comments
Multiline comments should be placed above the code they are describing and should be used for descriptions that are too complex to be explained in one line. Multiline comments must be formatted by a line break before and after the comment.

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

# Variables
### Declaration
All variables should be initialized as they are declared. Variables should usually be declared outside the `draw` function. A single space should be before the equal symbol (`=`).

Example:
```js
var programState = "loading";
```
### Naming
All variables should be descriptive as to what they are; no obscure abbreviations are to be used. Variables should be written in camel case.

Example:
```js
var maxApplicationLoadTime = 2000;
```
Illegal:
```js
var maxappload = 2000;
```
Exception:
All constant variables are to be written using the screaming snake case convention.
```
var PROGRAM_ID = 037192838;
```