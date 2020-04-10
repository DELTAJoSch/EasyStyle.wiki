# Window Base Control:
The WindowBase "control" isn't really a control in the classical sense of the term, instead it replaces the standard "Window" base-class.

## Usage
To change to this Window base from the standard window base, make sure you have the following reference in you XAML:
~~~xml
xmlns:easystyle="clr-namespace:EasyStyle;assembly=EasyStyle"
~~~

Simply change from
~~~xml
<Window
~~~
to the following:
~~~xml
<easystyle:WindowBase
~~~

## Properties
There are no additional properties - do note though that the title will _not_ be displayed when you change it here.