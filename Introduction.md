# SKScene Class

`SKScene` is a class implementing the `ISKScene` interface. It provides functionality for rendering scenes in SkiaSharp with support for transformations such as translation, rotation, and scaling.

## Properties

### MaxScale
- Type: `float`
- Description: Gets or sets the maximum scaling factor allowed for the scene. The default value is `8`.

### MinScale
- Type: `float`
- Description: Gets or sets the minimum scaling factor allowed for the scene. The default value is `1 / 8`.

### CenterBoundary
- Type: `SKRect`
- Description: Gets or sets the boundary within which the centre of the scene is constrained.

### ScreenCenter
- Type: `SKPoint`
- Description: Gets or sets the centre of the screen for the scene.

## Methods

### Render
- Parameters:
  - `canvas`: `SKCanvas` - The canvas on which to render the scene.
- Description: Renders the scene on the provided SkiaSharp canvas using the current transformation matrix.

### MoveByVector
- Parameters:
  - `vector`: `SKPoint` - The vector by which to move the scene.
- Description: Moves the scene by the specified vector while considering the centre boundary.

### MoveToPoint
- Parameters:
  - `point`: `SKPoint` - The point to which the scene should be moved.
- Description: Moves the scene to the specified point.

### Rotate
- Parameters:
  - `point`: `SKPoint` - The point around which to rotate the scene.
  - `radians`: `float` - The angle in radians by which to rotate the scene.
- Description: Rotates the scene around the specified point by the given angle in radians.

### RotateByRadiansDelta
- Parameters:
  - `point`: `SKPoint` - The point around which to rotate the scene.
  - `radiansDelta`: `float` - The delta angle in radians by which to rotate the scene.
- Description: Rotates the scene around the specified point by the given delta angle in radians.

### Zoom
- Parameters:
  - `point`: `SKPoint` - The point around which to zoom the scene.
  - `scale`: `float` - The scale factor by which to zoom the scene.
- Description: Zooms the scene around the specified point by the given scale factor.

### ZoomByScaleFactor
- Parameters:
  - `point`: `SKPoint` - The point around which to zoom the scene.
  - `scaleFactor`: `float` - The scale factor by which to zoom the scene.
- Description: Zooms the scene around the specified point by the given scale factor, considering the min and max scale constraints.

### GetCanvasPointFromViewPoint
- Parameters:
  - `viewPoint`: `SKPoint` - The point in view coordinates.
- Returns: `SKPoint` - The corresponding point in canvas coordinates.
- Description: Converts a point from view coordinates to canvas coordinates using the inverse of the transformation matrix.

### GetCenter
- Returns: `SKPoint` - The centre of the scene in canvas coordinates.
- Description: Gets the centre of the scene in canvas coordinates.

### GetAngleInRadians
- Returns: `float` - The angle of rotation in radians, within the interval [-pi to pi].
- Description: Gets the angle of rotation in radians using the current transformation matrix.

### GetScale
- Returns: `float` - The scaling factor of the scene.
- Description: Gets the scaling factor of the scene using the current transformation matrix.
