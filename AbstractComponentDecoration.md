This page introduces the AbstractComponentDecoration class that can be used to decoration JComponent objects without impacting any layout.

The AbstractComponentDecoration class provides similar functionality to the AbstractComponentDecorator described at the following page: http://rabbit-hole.blogspot.nl/2006/04/decoratingoverpainting-swing.html

However, the AbstractComponentDecoration is provided under a more permissive license.

Note that there are still some differences between the two.

The AbstractComponentDecoration class:
* Allows you to define the relative location of the decoration with respect to the decorated component, using the [Anchor](https://github.com/padrig64/ValidationFramework/blob/master/validationframework-swing/src/main/java/com/google/code/validationframework/swing/decoration/anchor/Anchor.java) and [https://github.com/padrig64/ValidationFramework/blob/master/validationframework-swing/src/main/java/com/google/code/validationframework/swing/decoration/anchor/AnchorLink.java](AnchorLink).