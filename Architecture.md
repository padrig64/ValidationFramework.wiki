-

# Maven artifacts

The ValidationFramework currently provides the following Maven artifacts:
* **validationframework-core**: this artifact is the basic layer that contains all the basic APIs and basic implementations that do not depend on a particular UI component library or other specific usage. Every project using the ValidationFramework should depend and use this artifact.
* **validationframework-swing**: this artifact is a layer built on top of the core and provides support of AWT/Swing by providing a specific implementation of triggers, data providers, rules and result handlers. Default sets of triggers based on components events (model change, focus loss, etc.), data providers retrieving the data from the components (model value, input text, etc.), rules depending on component formatters, and result handlers based on component decorations are provided.
* **validationframework-experimental**: this artifact some experimental implementations and utility classes that may one day be part of the validationframework-core or validationframework-swing artifacts. The classes of this artifact are not yet stable and their use is discouraged, unless you know what you are doing.

Other artifacts will be added in the future, for instance, a layer to support components from the JIDE and SwingX library (artifact **validationframework-swingx**), a layer to support JavaFX (artifact **validationframework-javafx**), etc.

# Main packages

* **validationframework.api**: Package containing all the base interfaces used and proposed by the framework. These interfaces are used to define triggers, data providers, rules, result handlers and basic validators connecting everything together.
* **validationframework.base**: Package containing some base implementations of the interfaces from the **api** package. Abstract implementations, default simple rules validating string input, boolean results manipulation, etc. are examples of package contents.
* **validationframework.swing**: Packaging containing implementations related to AWT/Swing. Triggers based on Swing components, data providers retrieving the data from component models, result handlers based on component decoration, etc., are examples of package contents.

Please refer to the Javadoc for further package decomposition and documentation.

# Core classes

## Triggers

![Triggers](http://yuml.me/diagram/scruffy/class/[Trigger{bg:palegreen}]^-.-[AbstractTrigger{bg:lightblue}], [AbstractTrigger]^-[ManualTrigger{bg:lightblue}], [AbstractTrigger]^-[ComponentPropertyChangeTrigger{bg:orange}], [Disposable]^-.-[ComponentPropertyChangeTrigger],
[AbstractTrigger]^-[JButtonActionTrigger{bg:orange}], [Disposable]^-.-[JButtonActionTrigger],
[AbstractTrigger]^-[JCheckBoxModelChangedTrigger{bg:orange}], [Disposable]^-.-[JCheckBoxModelChangedTrigger])

Trigger
  | _ _ AbstractTrigger
           |____ ManualTrigger
           |____ ComponentPropertyChangeTrigger
           |____ JButtonActionTrigger
           |____ JCheckBoxModelChangedTrigger

## Data providers
TODO

## Rules
TODO

## Result handlers
TODO

## Validators
TODO

# Swing support classes
TODO