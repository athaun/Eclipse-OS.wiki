# Comments
All comments should be written in the sentence case convention.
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
> Adding comments after the code can make it difficult to work on it in the future.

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
```js
var PROGRAM_ID = 037192838;
```
> Contants should never be changed in the program.
### Declaration
All variables should be initialized as they are declared. Variables should usually be declared outside the `draw` function. A single space should be before the equal symbol (`=`).

Example:
```js
var programState = "loading";
```

# Operators
All operators should always have a space before and after them.

Example:
```js
var goldenRatio = 1 + sqrt(5);
goldenRatio *= 0.5;

```
Illegal:
```js
var goldenRatio = 1+sqrt( 5 );
goldenRatio = goldenRatio*1/2;
```
Exception:
Incremental and decremental operators should not have a space before or after.
```js
counter++;
```
Exception:
Unary operators should not have a space before or after.
```js
var x = 5;
var y = -x;
```

# Brackets
There should be no space before or after an opening bracket. All closing brackets should have a single space after them.

Example:
```js
if(frameCount >= 1000) {
    . . .
}
```
> `if` statements should be replaced by `switch` statements where possible.

# Functions
### Naming
Like variables function names should be descriptive as to what they are; no obscure abbreviations are to be used. All functions should be written in the camel case convention.

Example:
```js
var formattedTime = function() {
    return hour() + ":" + minute() + ":" + second();
};
```
### Declaration
All functions should be declared outside of the `draw` function. It is encouraged to have a description comment before the function if neccessary.

```js
/*
To be used for printing important information to the console. Returns text with spaces in front of each scentence to compensate for the length.

Input:
"WARNING\n
Frame rate is critically low."

Output:
"           WARNING\n
Frame rate is critically low"
*/
var centeredText = function(string) {
    . . .
};
```
### Parameters
Parameters should be separated by a single comma (`,`) and a single space (` `), both when declaring and calling a function. Parameter names should be written in the camel case convention.

Example:
```js
var shellSort = function(array, shrinkFactor) {
    . . .
}
shellSort([2, 5, 3, 1], 1.2);
```


***


_If anything is wrong, missing or unclear please contact one of the Eclipse Development team lead developers._

_Refer to the [Google Javascript Style Guide](https://google.github.io/styleguide/javascriptguide.xml) page for more in-depth rules._