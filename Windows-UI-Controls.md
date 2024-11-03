/ [Home](https://github.com/gcarriveau/CalcmasterFractal/wiki) / Windows UI Controls

# User Interface Guide

## The user interface consists of two forms:
*LauncherForm.cs* \
The start up form from which the user can pick a fractal formula from a list and click a Go button.

*FractalDisplayForm.cs* \
This form that is opened when the Go button is clicked.  It displays the fractals and provides the navigation interface.

## Fractal Navigation
| Mouse Action | Result |
| -- | -- |
| Click | Zooms in, centering on the point that was clicked |
| Shift-Click | Enters Julia set mode showing the Julia set corresponding to the pixel that was clicked. |
| Ctrl-Click | Enters TheCalcmasterTwist mode showing a modified Julia set corresponding to the pixel that was clicked. |

## Keyboard Controls
| Key-down Action | Result |
| -- | -- |
| ESC | If the user is in one of the Julia set modes, it returns the user to the main fractal view.  Otherwise it closes the display form. |
| Arrow | Scrolls the fractal viewport UP, DOWN, LEFT, or RIGHT by 10 pixels |
| Numpad - | Zooms out from the center of the viewport. |
| R | Recalculates the random color palette. |

