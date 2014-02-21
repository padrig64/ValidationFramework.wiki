This page briefly presents the property binding capability of the ValidationFramework.

# Description

The proposed binding mechanism is similar to what JavaFX proposes: properties can be transformed, combined and slaved to other properties. The idea is not to replace or re-implement the whole mechanism of JavaFX, but rather to provide similar concepts in a very lightweight manner for non-JavaFX applications. This is particularly interesting for Swing applications.

# Concepts

Bind one way
Bind two ways
Transformation (and aggregation)
TBC...

# API

Properties implement the `ReadablePropery` interface, the `WritableProperty` interface, or both.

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

TBC...

# Swing support

TBC...

# JavaFX support

Property wrappers will be provided in the future to provide compatibility with JavaFX properties.