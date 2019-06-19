> Note that this functionality will probably be added within the applications object to make animations easier to use

This is a guide demonstrating how you might want to efficiently use animations in your Eclipse OS applications.

## Example
```js
var app = new App(function() {
    // Array holding all active animations
    this.animations = [];
    // Event callback, will be called once (and only once) the event is triggered
    this.onmouseover = function() {
        // Set initial transition value
        var transition = 0;
        // Push the animations function
        this.animations.push(function() {
            // Increment the animation
            transition += 0.1;
            // Make sure the transtiion variable doesn't exceed 1, to prevent glitches in animations
            transition = constrain(transition, 0, 1);
            // Animation code
            // Return true is transition variable is equal to 1, will indicate that the animation is complete
            return transtion === 1;
        });
    };
}, function() {
    // Application draw code
});
```
## Using events
Declare the event callbacks in the application's initialization function. These functions will be called once a certain event is triggered. Application-specific events should generally be triggered inside the application draw function.

For example, to display an animation every time the mouse is over the application, in the draw function you would include a simple event handler.
```js
// Inside the initialization function of the application
this.x = 100;
this.y = 100;
this.w = 250;
this.h = 75;
this.hovered = false;
this.mouseOver = function() {
    return (mouseX > this.x && mouseY > this.y && mouseX < this.x + this.w && mouseY < this.y + this.h);
};
// Inside the draw function of the application
if (this.mouseOver() && !this.hovered) {
    this.onmouseover();
}
```
> Note that JavaScript event methods are standardly written in the `oneventname` format.

In this example, we checked if the mouse was over the application using a `mouseOver` function we would have defined in the initialization function of the application. We also check if the mouse is already over the application using a property we would have defined in the initialization function as well, in this case, it's called `hovered`. This property would have to be set to `true` in the `onmouseover` method.

## Inside the animation
The function that is being pushed to the active animations array needs to include a few things:
1. An initial value for the transition variable
2. Incrementing to the transition variable
3. Constraining the transition variable
4. A return statement if the transition value is greater than 1

```js
// Inside the initialization function of the application
this.onevent = function() {
    var transition = 0;
    this.animations.push(function() {
        transition += 0.1;
        transition = constrain(transition, 0, 1);
        // Animation code
        return transtion === 1;
    });
};
```

## The animation itself
The code you put in the function along with the required few lines can be pretty much anything you want. You can access any of the object's properties and methods as long as they are defined.

The transition variable we declare is used as a timeline for the animation, it should generally range from 0 to 1 (to stay consistent with processing's lerp functions).

```js
// Inside the initialization function of the application
this.onmouserelease = function() {
    var transition = 0;
    this.animations.push(function() {
        transition += 0.1;
        transition = constrain(transition, 0, 1);
        this.fillColor = lerpColor(color(255, 0, 0), color(0, 255, 0), transition);
        return transtion === 1;
    });
};
```
In this example, when the `onmouserelease` event is called, the application will fade it's fill color from from red to green.

## Drawing animations
To display the animations stored in a animations array, we need to loop through and draw them until they return true remember that this means that the animation's transition is equal to 1, so it's finished).

```js
// Loop through the array in reverse (last to first), the loop will automatically stop when the value of `i` is lower than 0
for(var i = this.animations.length; i--;) {
    // Call the animation in the context of the application object, so that it can access any properties like `this.x`, etc
// Note that the animation is being called while in an if statement
    if (this.animations[i].call(this)) {
        // Remove the animation from the array if it's finished
        this.animations.splice(i, 1);
    }
}
```
This is but one way to accomplish this.