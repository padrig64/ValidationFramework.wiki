This page briefly presents the property binding capability of the ValidationFramework.

# Description

The proposed binding mechanism is somewhat similar to what JavaFX proposes: properties can be transformed, combined and slaved to other properties.

The idea is not to replace or re-implement the whole mechanism of JavaFX, but rather to provide similar concepts in a very lightweight manner for non-JavaFX applications. Even though there are big differences with JavaFX property binding, this is particularly interesting for Swing applications to greatly reduce boilerplate code when adding event listeners and reacting on events.

Properties and property binding will have a more prominent role in the ValidationFramework in the future, as they not only provide a convenient mechanism to perform validation, but more generally to implement the conditional logic of a user interface (e.g. enable login button only when username and password fields are filled in).

# Concepts

## Properties

Properties can typically be seen as observable entities that are wrappers around one value or a collection of values.

The ValidationFramework provides four kinds of property:
* Property: wrapper around a single value (any Object);
* Set property: wrapper around a [Set](https://docs.oracle.com/javase/tutorial/collections/interfaces/set.html);
* List property: wrapper around a [List](https://docs.oracle.com/javase/tutorial/collections/interfaces/list.html);
* Map property: wrapper around a [Map](https://docs.oracle.com/javase/tutorial/collections/interfaces/map.html).

## Readable and/or writable properties

Actually, not all properties are observable. Properties can be readable, writable or both.

A readable property:
* provides a getter method to retrieve its value;
* gives the possibility to add value change listeners to be notified whenever the value has changed (i.e. whenever a call to the getter would return a different value).

So a readable property is observable.

A writable property:
* provides a setter method to set its value.

So a property that is only writable is not observable.

## Binding

The property binding API of the ValidationFramework can be seen as a flow: whenever the value of a property changes, the value is read from the property, possibly transformed one or several times, and finally written to another property.

The binding API enforces strong typing. So it is not possible to slave a property holding a Boolean value to a property holding a String without transforming the value explicitly.

Note that it is possible to bind properties in both directions.

Also, it is possible to slave a single property to a collection of properties, to slave several properties to a single property, and to slave several properties to several other properties.

Additionally, it is possible to add your own change listener on a property to perform an action if you want to do more than just setting the value of a slave property.

## Inhibition

Properties can be inhibited to prevent the firing of change events.

This can be particularly handy to avoid firing useless change events. For example: when setting the value of a property several times, where only the last change is actually relevant; or when adding several properties to a composite property (for instance, at initialization time) and only one change event that englobes all additions should be fired.

Inhibition is therefore meant to be temporary.

Note that the ValidationFramework currently only supports inhibition on single-value properties, not only set properties, list properties or map properties.

# API

Single-value properties implement the `ReadableProperty` interface, the `WritableProperty` interface, or both.

The `ReadableProperty` interface allows to add `ValueChangeListener`s and to get the property value. The `WritableProperty` interface allows to set the property value.

Similarly, set properties implement the `ReadableSetProperty` and/or `WritableSetProperty` interfaces; list properties implement the `ReadableListProperty` and/or `WritableListProperty` interfaces; and map properties implement the `ReadableMapProperty` and/or `WritableMapProperty` interfaces.

Please refer to the [API source code](https://github.com/padrig64/ValidationFramework/tree/master/validationframework-core/src/main/java/com/google/code/validationframework/api/property) and its Javadoc for more information.

## Direct binding

The `Binder` utility class allows you to simply slave one or several properties to one or several properties, possibly transforming their values. The transformation is done by specifying a `Transformer` or a series of `Transformer`s. Refer to the Quick Reference pages of this Wiki for more information on `Transformer`s.

Here are some examples of usage.

Slaving a writable property to a readable property can be done as follows:
```java
Binder.read(readableProperty).write(writableProperty);
```

Slaving a writable property to a readable property after transforming it can be done as follows:
```java
Binder.read(readableProperty)
      .transform(transformer1)
      .transform(transformer2)
      .write(writableProperty);
```

Slaving several writable properties to a readable property can be done as follows:
```java
Binder.read(readableProperty).write(writableProperty1, writableProperty2);
```

Slaving a writable property to several readable properties after combining them can be done as follows:
```java
Binder.read(readableProperty1, readableProperty3)
      .transform(aggregator)
      .write(writableProperty);
```

Please refer to the [API source code](https://github.com/padrig64/ValidationFramework/tree/master/validationframework-core/src/main/java/com/google/code/validationframework/api/property) and its Javadoc for more information.

## Binding by wrapping

Currently proposed as an experimental feature, property binding by wrapping will allow you to compose and transform properties in an easy and extensible way.

The ValidationFramework will provide builders to compose properties out of other properties, using various operators, such as `and()`, `or()`, `not()`, `isEmpty()`, `toString()`, `multiply()`, etc.

For example, the following construction will be possible:
```java
ReadableProperty<Boolean> loginAllowed = and(isNotEmpty(username),
                                             isNotEmpty(password),
                                             iConfirmTicked);
```

Binding by wrapping will be available starting from release 4.0.0.

# Base support

The provided binding framework proposes simple readable/writable properties for basic data types, such as the `SimpleBooleanProperty`, `SimpleStringProperty`, `SimpleIntegerProperty`, etc.

These simple properties hold a value of the given type and that can be read and written.

Note that it is also possible to instantiate a simple property for your own data type using the `SimpleProperty<T>`.

Furthermore, the `base` package also contains convenient composite readable and/or writable properties.

Please refer to the [base package source code](https://github.com/padrig64/ValidationFramework/tree/master/validationframework-core/src/main/java/com/google/code/validationframework/base/property) and its Javadoc for more information.

# Swing support

The Swing support package provides common properties for Swing components. They can directly match the bean properties of the AWT/Swing components, for instance, `ComponentEnabledProperty`, `ComponentVisibleProperty`, `ForegroundProperty`, `DocumentTextProperty`, etc., or even be other properties, such as `ComponentRolloverProperty`, `ComponentFocusedProperty`.

This makes it easy to implement conditional logic in applications.

For example, in order to make a textfield enabled when a checkbox is selected, and the textfield disabled when the checkbox is not selected, the following line of code is sufficient:

```java
Binder.read(new JToggleButtonSelectedProperty(checkBox)).write(new ComponentEnabledProperty(textField));
```

In order to make the textfield disabled when the checkbox is selected, and the textfield enabled when the checkbox is not selected, the following line of code is sufficient:

```java
Binder.read(new JToggleButtonSelectedProperty(checkBox))
  .transform(new NegateBooleanTransformer())
  .write(new ComponentEnabledProperty(textField));
```

Refer to the source code for more information on what is available in the [Swing package](https://github.com/padrig64/ValidationFramework/tree/master/validationframework-swing/src/main/java/com/google/code/validationframework/swing/property).

# JavaFX support

JavaFX already has its own property binding mechanism that goes much further than what the ValidationFramework offers. So ValidationFramework does not currently provide any additional mechanism for JavaFX. 

However, convenient property wrappers may be provided in the ValidationFramework in the future to provide compatibility with JavaFX properties.

# Use in validators

The use of properties is supported by the `GeneralValidatorBuilder`. Any `ReadableProperty` can be used as a trigger and/or a data provider. Any `ReadableWritableProperty` can be used as a rule. And any `WritableProperty` can be used as a result handler.