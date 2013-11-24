This page introduces the AbstractComponentDecoration class that can be used to decorate JComponent objects (understand paint over) without impacting the layout.

# General information

It provides similar functionality to the AbstractComponentDecorator described at the following page: http://rabbit-hole.blogspot.nl/2006/04/decoratingoverpainting-swing.html, 

However, the AbstractComponentDecoration is provided under a more permissive license.

Note that there are still some differences between the two. The AbstractComponentDecoration class:
* Allows you to define the relative location of the decoration with respect to the decorated component, using an [AnchorLink](https://github.com/padrig64/ValidationFramework/blob/master/validationframework-swing/src/main/java/com/google/code/validationframework/swing/decoration/anchor/AnchorLink.java);
* Allows you to respond to input events (for instance, mouse rollover, etc.);
* Allows you to define a specific component to be used for clipping the decoration;
* Has a different API for you to provide a concrete implementation

# Concrete implementation

TBC

# Anchored location

TBC

# Size

TBC

# Input events handling

TBC

# Clipping

TBC
