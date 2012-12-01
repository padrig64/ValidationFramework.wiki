-

# Maven artifacts

The ValidationFramework currently provides the following Maven artifacts:
* **validationframework-core**: this artifact is the basic layer that contains all the basic APIs and basic implementations that do not depend on a particular UI component library or other specific usage. Every project using the ValidationFramework should depend and use this artifact.
* **validationframework-swing**: this artifact is a layer built on top of the core and provides support of AWT/Swing by providing a specific implementation of triggers, data providers, rules and result handlers. Default sets of triggers based on components events (model change, focus loss, etc.), data providers retrieving the data from the components (model value, input text, etc.), rules depending on component formatters, and result handlers based on component decorations are provided.
* **validationframework-experimental**: this artifact some experimental implementations and utility classes that may one day be part of the validationframework-core or validationframework-swing artifacts. The classes of this artifact are not yet stable and their use is discouraged, unless you know what you are doing.

Other artifacts will be added in the future, for instance, a layer to support components from the JIDE and SwingX library (artifact **validationframework-swingx**), a layer to support JavaFX (artifact **validationframework-javafx**), etc.

# Packages

* **validationframework.api**: 
* **validationframework.core**:
* **validationframework.swing**:

# Core classes
TODO

# Swing support classes
TODO