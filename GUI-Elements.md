### Docs
Everything but the sections below are the same, refer to the [Simple Element Docs](https://github.com/bhavjitChauhan/Simple-Elements/releases/tag/v2.0).

***

### Event Handling
Since Eclipse OS uses different methods of event handling, it must be done differently than shown in the docs. Use `if` statements to check if events are true instead. Everything else is as in the docs.

Example:
```js
var elements = [button1, slider1];
            
if(Mouse.released) {
    elements.forEach(function (element) {
        element.onmouserelease();
    });
}
```
| Event Name | Processing Function | EOS Equivlant
| --- | --- | ---|
| onmousepress | mousePressed | Mouse.pressed |
| onmouserelease | mouseReleased | Mouse.released |
| onmousedrag | mouseDragged | Mouse.dragged |
| onkeypress | keyPressed | Key.pressed |

### Configuration
Eclipse OS uses the following elements configuration.
```js
var config = {
    audioFeedback: null,
    animationStep: 0.2,
    font: createFont("sans-serif", 16),
    strokeWeight: 1,
    symbolWeight: 3,
    fill: {
        accent: color(184, 0, 0),
        outline: color(200),
        background: color(240),
        disabled: color(175),
        gradient: true
    },
    shadow: {
        min: 25,
        max: 27.5,
        fill: color(0, 0, 0, 2.5)
    },
    gradient: {
        startColor: color(255, 255, 255, 50),
        stopColor: color(255, 255, 255, 0),
        size: 25
    }
};
config.tooltip = {
    w: 25,
    h: 25,
    r: 50,
    arrowHeight: 3,
    padding: 10
};
config.button = {
    w: 75,
    h: 30,
    r: 50
};
config.symbolbutton = {
    r: 15
};
config.radiobutton = {
    r: 10
};
config.checkbox = {
    w: 20,
    h: 20,
    r: 50
};
config.slider = {
    w: 150,
    r: 10,
    min: 0,
    max: 100
};
config.pane = {
    w: 100,
    h: 125,
    r: 10
};
config.dropdown = {
    w: 125,
    h: 25,
    r: 50,
    items: 4
};
config.textbox = {
    w: 200,
    h: 30,
    r: 50,
    max: 20,
    live: true,
    obfuscation: "•",
    placeholder: " Vocal Search"
};
```


***


_Sections about using elements in Windows will be added soon._