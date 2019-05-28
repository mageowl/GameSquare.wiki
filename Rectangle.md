# Class: Rectangle
`new GameSquare.Rectangle(config)`
### Extends `GameSquare.Object2D`
### Jump to...
1. [Config](#Config)
2. [Methods](#Methods)
3. [Values](#Values)

## Config

`@Vector2 pos`: Defines the position of the rectangle.

`@Vector2 size`: Defines the size of the rectangle (When inputed as a object, the properties are not x and y, but width and height).

`@Object2D parent` (optional): Same as calling `parent.add(rectangle)`, where parent is the value, and rectangle is the rectangle.

`@String color` (optional, default value `"black"`): Css color value of the rectangle's fill color.

## Methods

`add(@Object2D obj)`: Adds obj as a child of the rectangle.

`destroy()`: Destroys the rectangle, and calls the `ondestroy` event.

## Values

`@Object2D parent`: The parent of the rectangle.

`@Array[Object2D] children` (read-only): The children of the rectangle.

`@JsObject componentLoadConfig`:

* `@Object2D thisObj`: The rectangle.
* `@Array[String] addedComponents`: The components added to the rectangle.
* `@JsObject componentData` (DNE): Data from added components.
