This page briefly presents the property binding capability of the ValidationFramework.

# Description

The proposed binding mechanism is somewhat similar to what JavaFX proposes: properties can be transformed, combined and slaved to other properties. The idea is not to replace or re-implement the whole mechanism of JavaFX, but rather to provide similar concepts in a very lightweight manner for non-JavaFX applications. This is particularly interesting for Swing applications.

# Concepts

The property binding can be seen as a flow: whenever the value of a property changes, the value is read from the property, then transformed zero, one or several times, and final written to another property.

Note that it is possible to bind properties both ways.

Also, it is possible to slave a property to several a collection of properties, to slave several properties to a single property, and to slave several properties to several other properties.

Finally, it is possible to add your own change listener on properties to perform an action if you do not want to set a slave property.

# API

Properties implement the `ReadablePropetry` interface, the `WritableProperty` interface, or both.

The `ReadableProperty` interface allows to add `ChangeListener`s and to get the property value. The `WritableProperty` interface allows to set the property value.

The `Binder` utility class allows you to simply slave one or several properties to one or several properties, possibly transforming the values. The transformation is done by specifying a `Transformer` or a series of `Transformer`s.

Here are some examples of usage.

Slaving a writable property to a readable property can be done as follows:
```java
Binder.from(readableProperty).to(writableProperty);
```

Slaving a writable property to a readable property after transforming it can be done as follows:
```java
Binder.from(readableProperty).transform(transformer1).transform(transformer2).to(writableProperty);
```

Slaving several writable properties to a readable property can be done as follows:
```java
Binder.from(readableProperty).to(writableProperty1, writableProperty2);
```

Slaving a writable property to several readable properties after combining them can be done as follows:
```java
Binder.from(readableProperty1, readableProperty3).transform(aggregator).to(writableProperty);
```

# Base support

The provided binding framework proposes simple readable/writable properties for basic data types, such as the `BooleanProperty`, `StringProperty`, `IntegerProperty`, etc. It is also possible to instantiate a simple property for your own data type using the `SimpleProperty<T>`.

Furthermore, the base package also convenient composite readable and/or writable properties.

# Swing support

The Swing support package provides some common properties for Swing components. They directly match the bean properties of the components, for instance, `EnabledProperty`, `VisibleProperty`, `ForegroundProperty`, `TextProperty`, etc.

This makes it easy to implement conditional logic in applications.

# JavaFX support

Property wrappers will be provided in the future to provide compatibility with JavaFX properties.

# Use in validators

Property support will soon be added to the validator builders, such as the `GeneralValidatorBuilder`, what will allow you to use properties as trigger (any readable property), data provider (any readable property), rule (any readable/writable property), result handler (and writable property), or even transformers (any readable/writable property).