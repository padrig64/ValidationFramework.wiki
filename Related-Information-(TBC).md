This page explains the origin of the ValidationFramework, the problems it is means to solve and the philosophy behind it.

# Motivation

## Original problem

TODO

Extensive work with Swing

Swing: lots of code for simple validation

Swing: lots of redundant code, re-use needed

Swing: no real structure for form validation or more complex validation

Large projects: lots of redundant code for a same thing, user interaction consistency left to programmers

## Potential third-party solutions

TODO

Other frameworks: easy to use but not flexible enough

Other frameworks: very flexible but still a lot of code to be written

Other frameworks: not covering validation from triggers till actual feedback presentation (not only validation error messages) 

Other framework: license too restrictive

## Custom solution

TODO

### Analysis

TODO

From A to Z

Binding with domain models and back-end

Separated from binding, validation may be needed before binding

Support for custom controls

Validation not necessarily at domain model level, because possibly single M for multiple VC and vice-versa

Support for other frameworks than Swing

Multiple validation philosophies

Validation of components not in a form of a form

ValidationFramework => One of the most permissive license

4 keys concepts that are highly re-usable, customizable, and new implementations easy to implement

 |_ Trigger: when to validate

 |_ DataProvider: what to validate (gathering the data to be validated, not always in the component under user interaction and showing feedback)

 |_ Rule: how to validate (producing validation results, not only boolean)

 |_ ResultHandler: what to do with the validation result (feedback, conditional logic, data binding, etc.)

Validator glues everything together

Same mechanism everywhere, convenience layer on top of it => easy to understand and maintain

No particular need of special component to validate or to show validation result, although still possible if wanted

Swing layer: allow commit to component's model, but not domain model => easiest to implement proper interaction

Not based on reflection/introspection: rely on compilation has much as possible => many programming errors detected at compile time, not at runtime

Not primarily based on annotations: hard to achieve something relying on compilation and IDE auto-completion

Programmer in control on what thread validation should occur

### Requirements summary

TODO

# Input and third-party solutions