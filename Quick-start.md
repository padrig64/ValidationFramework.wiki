This page gives information to help you get started quickly.

# Project setup

If you are using Maven and have access to the internet from your development environment, you may simply add the following dependencies to your Maven project:
```xml
<dependency>
    <groupId>com.google.code.validationframework</groupId>
    <artifactId>validationframework-core</artifact>
    <version></version>
</dependency>
<dependency>
    <groupId>com.google.code.validationframework</groupId>
    <artifactId>validationframework-swing</artifact>
    <version></version>
</dependency>
```

# Basics

Each validation (for instance, of an input field) is implemented using a validator. A validator needs the following elements:
 * One or more triggers to start the validation process: triggers can be initiated, for instance, on each key stroke in an input field, when a checkbox is ticked, when some event happens in the system, etc.;
 * One or more data providers to retrieve the data to be validated whenever the triggers are initiated: data providers can, for instance, read the text from an input field, get some data from the database, etc.;
 * One or more rules to validate the provided data and produce validation results: rules can, for instance, make sure the number entered by the user is of the correct format, check whether some text matches a regular expression, verify that some mandatory fields are filled in, check several fields against each other, etc.; validation results can be, for instance, a boolean (true for valid, false for invalid), an enumeration (OK, STRING_TOO_LONG, STRING_TOO_SHORT, and so on), etc.;
 * One or more result handlers to process the rule results: result handlers can, for instance, give feedback to the user by making the border of the input field red, show an error icon, show a green check mark, make some components (in-)sensitive, make some components (in-)visible, etc..

Some data providers, rules, result handlers and validators may use transformers to convert the manipulated data. For transformers may be used to convert formatted textfield input before passing it to the rules, to aggregate all the boolean results from all rules before passing the overall result to the result handlers, etc..

Typically, in case of validation of input fields, one validator is used to validate one input field. You may use additional validators to perform group validation: for instance, one validator for each input field, one validator to validate the fields against each other, and one validator to aggregate the results of several groups and enable/disable an Apply button. So the ValidationFramework allows to structure easily the validation inside dialog windows, main frames, etc.

Refer to the quick reference below for a quick overview of triggers, data providers, rules, result handlers, validators and transformers the ValidationFramework provides by default, or browse through the different Java packages.

You may even implement your own in order to fill some needs very specific to your project. The interfaces are very simple.

# Code examples

## Validation of a single field

TODO 

## Validation of multiple independent fields

TODO

## Validation of multiple dependent fields

TODO

## More examples

For more examples, you may check the [validationframework-demo](https://github.com/padrig64/ValidationFramework/tree/master/validationframework-demo) module in the source code.