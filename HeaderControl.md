# HeaderControl
This control is used to supply a WindowBase-Window with drag-, maximize-, minimize-, and close-support.

## Usage
The easystyle [WindowBase](WindowBase) removes the standard title bar - this means that support for closing, minimizing, maximizing and dragging the window will be lost. To add this back to the window the HeaderControl should be used.

Simply add a row with a static height to your main content grid. As a general rule, 35px will look quite good - you can, of course, resize it as you please!

To add the HeaderControl, simply add the following:
~~~xml
<easystyle:HeaderControl Grid.Row="0">
~~~
and the control should appear.
## Properties
This control has 2 additional properties:
### TitleText
This property contains the title that should be displayed at the top of the window.
### DarkMode
This boolean property changes the HeaderControl's look depending on its value: If set to true, the HeaderControl will enter a dark-themed mode.