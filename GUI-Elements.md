### Docs
Refer to the [Simple Element Docs](https://github.com/bhavjitChauhan/Simple-Elements/wiki).

### Event Handling
Since Eclipse OS uses different methods of event handling, it must be done differently than shown in the docs. Use `if` statements to check if events are true instead. Everything else is as in the docs.

Example:
```js
var elements = [button1, slider1];
            
if(mouse.released) {
    elements.forEach(function (element) {
        element.onmouserelease();
    });
}
```


***


_Sections about using elements in Windows will be added soon._