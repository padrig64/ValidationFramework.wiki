-

# Description

The ValidationFramework is a set of base classes, interfaces and utilities to help in implementing full-featured validation in Java. Although it is mainly targeted for validation of user input, it can be applied to other domains as well.

The ValidationFramework provides facilities to implement the complete validation process from the moment it is triggered, till the processing of the validation result(s). It is based on the following four concepts:

 1. Triggers: they trigger the whole validation process (for instance, whenever the user presses a key, whenever some data needs to be stored in a database, etc.);
 1. Data Providers: they read, gather and provide the data to be validated whenever the validation process is triggered (for instance, reading a value from an input field, retrieving some data from a database, etc.);
 1. Rules: they validate the data provided by the data providers (for instance, checking the length of a string, checking that some data is of a specific type, checking that a value is within a specific range, checking that an XML string matches an XSD schema, etc.) and produce validation results (for instance, string too long, value valid, value invalid, value out of range, parse error at a specific line, etc.);
 1. Result Handlers: they perform some action based on the validation results produced by the rules (for instance, giving feedback to the user by showing an error dialog, enabling/disabling some components, logging errors, connecting to a server, etc.).

The ValidationFramework is provided under the [Simplified BSD License (2-clause)](https://raw.github.com/padrig64/ValidationFramework/master/LICENSE.txt).

# Goal

Most of the Java validation frameworks and engines available on the internet have at least one of the following issues:
 * They are very simple to use, but not flexible enough: their limit is quickly reached;
 * They are very flexible, but become very complex to use: they require a lot of configuration and/or code to be written to achieve goals;
 * They do not cover the whole process of validation, from the moment it is triggered till the end processing of the results;
 * They are not free and/or open-source, or their license is not permissive enough to integrate with other projects and to be used in commercial products.

The ValidationFramework is meant to overcome all these issues. The ultimate goal is to be very flexible, and yet very easy and ready to use, to cover the whole validation process from A to Z, and to be provided under a permissive license.

# Features

This library can already be used and will continue to grow. The expected features are given in the list below. Items marked with (v) are already implemented and are part of the framework. Items marked with (~) are partially implemented in the framework. Items marked with (-) are yet to be implemented but will be part of the framework in the future. But this does not mean that they cannot be achieved using this framework.

**Input validation**

 * (v) Instant validation (for example, on each key stroke);
 * (v) Delayed validation (for example, when focus is lost or when the ENTER key is pressed, or when Apply button is pressed);
 * (v) Validation on individual components;
 * (v) Validation on groups of components without inter-dependencies;
 * (v) Validation on groups of components with inter-dependencies;
 * (v) Validation of groups within groups;
 * (-) Validation of heterogeneous fields and sub-groups;
 * (v) Syntax validation and semantic validation;
 * (v) Support for tables: per-cell validation;
 * (v) Support for tables: per-column validation.

**Feedback**

 * (v) Instant feedback;
 * (-) Delayed feedback;
 * (-) Value proposal in case of error (either automatic proposal for related components within a group), that is to say automatic correction of related components;
 * (v) Conditional logic for components (for example, enabling/disabling of an Apply button in case of valid/invalid input);
 * (v) Simple set of decorations for user assistance (icons, convenient tooltips, hints, etc.), staying close to the current look-and-feel.
 * (~) Extended set of decorations for user assistance.

**Easy and extendable**

 * (v) Very simple to use;
 * (v) Most generic concepts as possible (validation trigger -> data reader -> validation algorithm -> validation rules -> validation results -> feedback to user -> component decorations);
 * (v) Easily pluggable to custom/special components;
 * (v) Bundled support for Swing components;
 * (-) Bundled support for JavaFX 2;
 * (-) Bundled support for other libraries;
 * (v) Allow validation not only for GUI components through pluggable architecture (however, GUI validation is the focus of the framework);
 * (v) Flexibility of use (one validator for the whole application, or one validator per input component, or whatever);
 * (v) Ease of use (for the programmer), possibly through a simple DSL;
 * (~) Extended DSL for even more convenient use;
 * (v) Allow to plug custom rules (of course);
 * (v) Allow to plug custom feedbacks;
 * (v) Allow to plug custom decorations;
 * (v) Allow to plug custom validation/feedback algorithms;
 * (V) Consistent implementation of input validation throughout a whole application;
 * (-) Set the validation to a certain state (for example, forcing invalidation and/or its feedback);
 * (~) Anything useful you can imagine.

**Misc**

 * (-) Support for runtime look-and-feel switches for bundled feedback implementations;
 * (-) Easily pluggable to some other validation frameworks like Commons Validator framework from Jakarta, etc.

# Downloads

The main site is hosted on GitHub: [http://padrig64.github.com/ValidationFramework/](http://padrig64.github.com/ValidationFramework/)

The source code is also hosted on GitHub: [https://github.com/padrig64/ValidationFramework/](https://github.com/padrig64/ValidationFramework/)

Maven artifacts will soon be available on Maven Central.