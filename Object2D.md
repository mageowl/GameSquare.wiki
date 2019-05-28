# Class: Object2D
`new GameSquare.Object2D(config)`

_Note: Do not confuse with regular objects: `{}`(reg.) vs. `new GameSquare.Object2D({...})`._

### Jump to...
1. [Config](#Config)
2. [Methods](#Methods)
3. [Values](#Values)

## Config

`@Vector2 pos`: Defines the position of the object.

`@Object2D parent` (optional): Same as calling `parent.add(rectangle)`, where parent is the value, and rectangle is the rectangle.

## Methods

`add(@Object2D obj)`: Adds obj as a child of the object.

`destroy()`: Destroys the object, and calls the `ondestroy` event.

## Values

`@Object2D parent`: The parent of the object.

`@Array[Object2D] children` (read-only): The children of the object.

`@JsObject componentLoadConfig`:

* `@Object2D thisObj`: The object.
* `@Array[String] addedComponents`: The components added to the object.
* `@JsObject componentData` (DNE): Data from added components.