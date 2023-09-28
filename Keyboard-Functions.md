To easily use the keyboard:

```
const {keyboard} = jsautogui // jsautogui has to be defined
// or
import {keyboard} from "jsautogui" // modulejs
// or
const {keyboard} = require("jsautogui") // commonjs
```

## .press(key1, key2...)

Presses a button on the keyboard.

```js
keyboard.press("a")

keyboard.press("a", "shift")
```

## .down(key1, key2...)

Presses a button down on the keyboard and doesn't release back.

```js
keyboard.down("a")

keyboard.down("a", "shift")
```

## .up(key1, key2...)

Releases a buttpn on the keyboard.

```js
keyboard.up("a")

keyboard.up("a", "shift")
```

## .write(text1, text2...)

Writes text for the keyboard.

```js
keyboard.write("Hello, world!")

keyboard.write("Hello, world!", "I am alive!")
```

## .hotkey(key1, key2...)

Presses as a hotkey. First presses down all keys and releases them back up after pressing them all down.

```js
keyboard.hotkey("control", "c")
keyboard.hotkey("control", "v") // you are now officially a programmer
```