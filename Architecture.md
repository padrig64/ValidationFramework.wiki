-

# Maven artifacts

The ValidationFramework currently provides the following Maven artifacts:
* **validationframework-core**: this artifact is the basic layer that contains all the basic APIs and basic implementations that do not depend on a particular UI component library or other specific usage. Every project using the ValidationFramework should depend and use this artifact.
* **validationframework-swing**: this artifact is a layer built on top of the core and provides support of AWT/Swing by providing a specific implementation of triggers, data providers, rules and result handlers. Default sets of triggers based on components events (model change, focus loss, etc.), data providers retrieving the data from the components (model value, input text, etc.), rules depending on component formatters, and result handlers based on component decorations are provided.
* **validationframework-experimental**: this artifact some experimental implementations and utility classes that may one day be part of the validationframework-core or validationframework-swing artifacts. The classes of this artifact are not yet stable and their use is discouraged, unless you know what you are doing.

Other artifacts will be added in the future, for instance, layers to support components from the JIDE and SwingX library, layers to support JavaFX, etc.

# Packages

The ValidationFramework has the following basic package structure:
* validationframework
** api
*** trigger
*** dataprovider
*** rule
*** resulthandler
*** validator
** base
*** trigger
*** dataprovider
*** rule
*** resulthandler
*** validator
** swing
*** trigger
*** dataprovider
*** rule
*** resulthandler

It is encourage for

TODO

# Core classes
TODO

# Swing support classes
TODO