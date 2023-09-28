What animations of JSAutoGUI let you to do is smoothly move/drag your mouse to a position.

Animations have 3 arguments.

1) Duration - (In milliseconds, default = 0) This is the time it takes for mouse to move from its current position to the target position.
2) Tween - (default = jsautogui.mouse.LinearTween) This is a function input that determines how the animation should work.
3) DeltaTime - (default = 50) This doesn't change the visual that much unless you increase it to a number like 100. This basically determines how laggy it should be.

```js
jsautogui.mouse.moveTo(x, y, duration, tweenFunction, deltaTime)

jsautogui.mouse.moveRel(x, y, duration, tweenFunction, deltaTime)

jsautogui.mouse.dragTdo(x, y, duration, tweenFunction, deltaTime)

jsautogui.mouse.dragRel(x, y, duration, tweenFunction, deltaTime)
```

## Constructing the tween function

The default linear tween as an example:

```js
function linear(dx, dy, steps) {
    const stepVector = {x: dx / steps, y: dy / steps}
    return currentStep => {
        jsautogui.mouse.moveRel(stepVector.x, stepVector.y)
    }
}
```

The initial arguments of a tween are:

1) dx - The amount of pixels to move in the X axis.
2) dy - The amount of pixels to move in the Y axis.
3) steps - The amount steps the returned function will be ran.

The returned value of a tween function should be a function that has the argument:

1) currentStep - The current step the process is in.

That's all!