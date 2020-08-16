# Planned Features

## Features to work on first

* Copying a selection
* Create a new frame based on current frame
    * i.e. duplicate frame

## Future

* Line tool with thicker lines
    * requires line tool to work with Box object?
* Flip-Y, Flip-X, Rotate 90 deg clockwise/counterclockwise (by selection)
    * for rotate, what happens to non-square selections?
    * for both, is the selection rotated/flip relative to itself or the center of the whole grid?
* Resize selection in select tool
    * image scaling
* Zooming, panning, (and rotating?) drawing window
    * with non-square grids allowed, rotating can be ambiguous
    * zooming might not be very useful if the max dimension size is only 64x64
* Key triggers for tools / Keybindings
    * can be implemented as a attribute of the Tool object, so it can be easily displayed
    * can parse this attribute so that keypress event listeners are dynamically created

## Distant Future

* Layers
* pixelart GIFs