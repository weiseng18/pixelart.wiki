# Features

## Tools

### Keybindings

* Key triggers for tools / Keybindings
    * currently cannot be customized

### What are the available tools?

* Pencil Tool
    * Can change pencil/eraser size
    * [Left Click] Paint (can drag)
    * [Right Click] Erase (can drag)
    * [Middle Click] Eyedropper (on the drawing area)
        * alternatively can be selected in the tools area so that it becomes the primary function, i.e. left click
* Eyedropper Tool
* Select Tool
* Move Tool
* Undo/Redo Tool
* Fill Tool
* Line Tool
* Flip-Y Tool (flips grid about the y-axis)
* Flip-X Tool (flips grid about the x-axis)
* Rotate 90 degrees Clockwise Tool
* Rotate 90 degrees Counterclockwise Tool

## Frames

* Implemented GUI for frames
    * Frames will allow the user to work on several .pix at once, will be used in a future update where the user can create pixelart GIFs
* Add frame
* Duplicate frame
* Delete frame
* Drag and drop for frames
    * Can re-order current frames

## Start Menu

* Start from scratch
    * Can choose dimensions
* Continue from where you left off
    * Loads from localStorage
* Load from local .pix
    * Loads from local .pix file

## Top Menu

* Basic saving/loading (.pix/.frames)
* Add frame
    * blank frame
    * duplicate frame
* Delete frame
* Export to PNG, GIF
    * can customize scaling, delay

## Color Pickers

* Color slider/palette to pick color
    * can also view current hex value/rgb
* Choose color by hex value/RGB
* Color History
    * Add a color by either using the eyedropper tool or pressing "Add Color To History"
    * The reason why it is not updated on mousemove on #color_body is that the action of mousemove is the user attempting to find the desired color, and not a confirmation
    * The reason why it is not update on mouseup on #color_body is that the action of mouseup, or even drawing, does not necessarily means that the user wants it in the history (This was previously set to add to history, but because of the functionality to pick a color based on RGB values and hex values, it has been decided that it would be better to be left to the user to decide)