This page introduces the [AbstractComponentDecoration](https://github.com/padrig64/ValidationFramework/blob/master/validationframework-swing/src/main/java/com/google/code/validationframework/swing/decoration/AbstractComponentDecoration.java) class that can be used to decorate JComponent objects (understand paint over) without impacting the layout of the parent containers and window.

# General information

It provides similar functionality to the [AbstractComponentDecorator](http://sourceforge.net/p/furbelow/code/) described on [The Rabbit Hole blog](http://rabbit-hole.blogspot.nl/2006/04/decoratingoverpainting-swing.html).

However, the AbstractComponentDecoration is provided under a more permissive [license](https://raw.github.com/padrig64/ValidationFramework/master/LICENSE.txt).

Note that there are some differences between the two. The most notable ones are the following:
* The AbstractComponentDecoration class allows you to define the relative location of the decoration with respect to the decorated component, using an [AnchorLink](https://github.com/padrig64/ValidationFramework/blob/master/validationframework-swing/src/main/java/com/google/code/validationframework/swing/decoration/anchor/AnchorLink.java);
* The AbstractComponentDecoration class allows you to respond to input events (for instance, mouse rollover, etc.);
* The AbstractComponentDecoration class allows you to define a specific component to be used for clipping the decoration;
* The AbstractComponentDecoration class has a different API for you to provide a concrete implementation.
* The AbstractComponentDecoration class may not support all exotic layout constructions that the AbstractComponentDecorator supports.

# Concrete implementation

TBC

# Anchored location

TBC

# Dynamic size

TBC

# Input events handling

TBC

# Clipping

TBC