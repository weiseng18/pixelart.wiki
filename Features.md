# Basic Features

## Tools

* Pencil Tool
    * [Left Click] Paint (can drag)
    * [Right Click] Erase (can drag)
    * [Middle Click] Eyedropper (on the drawing area)
        * alternatively can be selected in the tools area so that it becomes the primary function, i.e. left click
* Eyedropper Tool
* Select Tool
* Move Tool

## Top Menu

* Basic saving/loading (to localStorage)
* Export to PNG

## Color Pickers

* Color slider/palette to pick color
    * can also view current hex value/rgb
* Choose color by hex value/RGB
* Color History
    * Add a color by either using the eyedropper tool or pressing "Add Color To History"
    * The reason why it is not updated on mousemove on #color_body is that the action of mousemove is the user attempting to find the desired color, and not a confirmation
    * The reason why it is not update on mouseup on #color_body is that the action of mouseup, or even drawing, does not necessarily means that the user wants it in the history (This was previously set to add to history, but because of the functionality to pick a color based on RGB values and hex values, it has been decided that it would be better to be left to the user to decide)

# Planned Features

## Features to work on first

* Undo/Redo Tool
* Set custom color palettes

## Future

* Key triggers for tools / Keybindings
* Rotate Tool
* Resizing (and rotating?) drawing window
* Choosing the dimensions of the drawing area
    * requires rework of saving/loading to localStorage (or maybe don't use localStorage at all?)
    * requires rework of HTML dimensions calculation

### Distant Future

* pixelart GIFs