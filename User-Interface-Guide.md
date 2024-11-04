/ [Home](Home) / User Interface Guide

## User Interface Components:
*LauncherForm.cs* \
The start up form from which the user can pick a fractal formula from a list and click a Go button.

*FractalDisplayForm.cs* \
This form that is opened when the Go button is clicked.  It displays the fractals and provides the navigation interface.

## Fractal Navigation
| Mouse Action | Result |
| - | - |
| Click | Zooms in, centering on the point that was clicked |
| Shift-Click | Enters Julia set mode showing the Julia set corresponding to the pixel that was clicked. |
| Ctrl-Click | Enters TheCalcmasterTwist mode showing a modified Julia set corresponding to the pixel that was clicked. |

## Keyboard Controls
| Key-down Action | Result |
| - | - |
| ESC | If the user is in one of the Julia set modes, it returns the user to the main fractal view.  Otherwise it closes the display form. It's also used to close the context menu if it is open. |
| Arrow Key | Scrolls the fractal viewport UP, DOWN, LEFT, or RIGHT by 10 pixels |
| Numpad - | The minus sign key (-) zooms out from the center of the viewport. |
| R | (R)ecalculates the color palette selecting a new random starting color. |
| I | (I)nvert iterations toggle; switches between selecting a pixel color based on colors\[iterations for pixel\] or max(colors\[\]) - colors][iterations for pixel\]. |


## Context Menu

Right-clicking anywhere on the fractal display form will show a context menu.

| Menu Item | Description |
| - | - |
| Color Algorithm | A list from which you can select an algorithm for generating the color pallete array. |
| Palette Half Cycle Value | A dropdown list for selecting the number of increments between lightest and darkest Saturation and Value for a color in the palette's color array. |
