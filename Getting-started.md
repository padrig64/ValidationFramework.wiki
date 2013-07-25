This page gives information to help you get started quickly.

# Basics

Each validation is implemented using a validator. A validator needs the following elements:
 * One or more triggers to start the validation process: triggers can be initiated, for instance, on each key stroke in an input field, when a checkbox is ticked, when some event happens in the system, etc.;
 * One or more data providers to retrieve the data to be validated whenever the triggers are initiated: data providers can, for instance, read the text from an input field, get some data from the database, etc.;
 * One or more rules to validate the provided data and produce validation results: rules can, for instance, make sure the number entered by the user is of the correct format, check whether some text matches a regular expression, verify that some mandatory fields are filled in, check several fields against each other, etc.; validation results can be, for instance, a boolean (true for valid, false for invalid), an enumeration (OK, STRING_TOO_LONG, STRING_TOO_SHORT, and so on), etc.;
 * One or more result handlers to process the rule results: result handlers can, for instance, give feedback to the user by making the border of the input field red, show an error icon, show a green check mark, make some components (in-)sensitive, make some components (in-)visible, etc..

Some data providers, rules, result handlers and validators may use transformers to convert the manipulated data. For transformers may be used to convert formatted textfield input before passing it to the rules, to aggregate all the boolean results from all rules before passing the overall result to the result handlers, etc..

Typically, in case of validation of input fields, one validator is used to validate one input field. You may use additional validators to perform group validation: for instance, one validator for each input field, one validator to validate the fields against each other, and one validator to aggregate the results of several groups and enable/disable an Apply button. So the ValidationFramework allows to structure easily the validation inside dialog windows, main frames, etc.

Refer to the quick reference below for a quick overview of triggers, data providers, rules, result handlers, validators and transformers the ValidationFramework provides by default, or browse through the different Java packages.

You may even implement your own in order to fill some needs very specific to your project. The interfaces are very simple.

# Project setup

Simply grab the JAR files from the latest build of the ValidationFramework from the [build/](https://github.com/padrig64/ValidationFramework/tree/master/build) directory and put them into your class path.

# Code examples

## Validation of a single field

TODO 

## Validation of multiple independent fields

TODO

## Validation of multiple dependent fields

TODO

## More examples

For more examples, you may check the [validationframework-demo](https://github.com/padrig64/ValidationFramework/tree/master/validationframework-demo) module in the source code.

# Quick reference

## Triggers

Triggers start the validation process when validation is needed.

Here is a list of all concrete triggers available in the validationframework-core and validationframework-swing modules:

Component           | Trigger                                   | Description
--------------------|-------------------------------------------|---------------------------------------------
-                   | ManualTrigger                             | Triggered upon call to fireTriggerEvent().
-                   | ResultCollector                           | Triggered whenever it processes the result of another validator.
-                   | InvokeLaterTrigger                        | Trigger wrapper to re-schedule later on the Event Dispatch Thread.
Component           | ComponentPropertyChangeTrigger            | Triggered whenever any of the specified component property is changed.
JComponent          | JComponentFocusGainedTrigger              | Triggered whenever the component gains the focus.
JComponent          | JComponentFocusLostTrigger                | Triggered whenever the component loses the focus.
JButton             | JButtonActionTrigger                      | Triggered whenever the button is actioned.
JCheckBox           | JCheckBoxModelChangedTrigger              | Same as JToggleButtonModelChangedTrigger and provided for convenience.
JComboBox           | JComboBoxCanceledTrigger                  | Triggered whenever the combobox is closed by cancelation.
JComboBox           | JComboBoxClosedTrigger                    | Triggered whenever the combobox is closed without cancelation.
JComboBox           | JComboBoxModelChangedTrigger              | Triggered whenever the combobox value changes.
JComboBox           | JComboBoxOpenedTrigger                    | Triggered whenever the combobox is opened.
JEditorPane         | JEditorPaneDocumentChangedTrigger         | Same as JTextComponentDocumentChangedTrigger and provided for convenience.
JFormattedTextField | JFormattedTextFieldDocumentChangedTrigger | Same as JTextComponentDocumentChangedTrigger and provided for convenience.
JFormattedTextField | JFormattedTextFieldFocusGainedTrigger     | Same as JComponentFocusGainedTrigger and provided for convenience.
JFormattedTextField | JFormattedTextFieldFocusLostTrigger       | Same as JComponentFocusLostTrigger and provided for convenience.
JList               | JListModelChangedTrigger                  | Triggered whenever the content of the list changes.
JList               | JListSelectionChangedTrigger              | Triggered whenever the selection in the list changes.
JPasswordField      | JPasswordFieldDocumentChangedTrigger      | Same as JTextComponentDocumentChangedTrigger and provided for convenience.
JRadioButton        | JRadioButtonModelChangedTrigger           | Same as JToggleButtonModelChangedTrigger and provided for convenience.
JSlider             | JSliderModelChangedTrigger                | Triggered whenever the slider value changes.
JSpinner            | JSpinnerEditorModelChangedTrigger         | Triggered whenever the content of the text editor in the spinner changes.
JSpinner            | JSpinnerModelChangedTrigger               | Triggered whenever the value of the spinner changes.
JTable              | JTableComboBoxEditorModelChangedTrigger   | Triggered whenever the value of combobox editor for a specified cell in the table changes.
JTable              | JTableTextEditorModelChangedTrigger       | Triggered whenever the content of the text editor for a specified cell in the table changes.
JTextArea           | JTextAreaDocumentChangedTrigger           | Same as JTextComponentDocumentChangedTrigger and provided for convenience.
JTextComponent      | JTextComponentDocumentChangedTrigger      | Triggered whenever the content of the text component changes.
JTextField          | JTextFieldDocumentChangedTrigger          | Same as JTextComponentDocumentChangedTrigger and provided for convenience.
JTextField          | JTextFieldFocusGainedTrigger              | Same as JComponentFocusGainedTrigger and provided for convenience.
JTextField          | JTextFieldFocusLostTrigger                | Same as JComponentFocusLostTrigger and provided for convenience.
JTextPane           | JTextPaneDocumentChangedTrigger           | Same as JTextComponentDocumentChangedTrigger and provided for convenience.
JToggleButton       | JToggleButtonModelChangedTrigger          | Triggered whenever the toggle button is selected/de-selected.

## Data providers

Data provides retrieve the data to be validation the triggers are initiated.

Here is a list of all concrete data providers available in the validationframework-core and validationframework-swing modules:

Component           | Data provider                             | Output                | Description
--------------------|-------------------------------------------|-----------------------|---------------------
-                   | ResultCollector                           | \<RHI\>               | Provides the result of another validator.
ButtonGroup         | ButtonGroupSelectedIndexProvider          | Integer               | Provides the index of the selected checkbox, radio button or toggle button in the button group.
ButtonGroup         | ButtonGroupSelectedButtonModelProvider    | ButtonModel           | Provides the return value of ButtonGroup#getSelection().
JCheckBox           | JCheckBoxValueProvider                    | Boolean               | Same as JToggleButtonValueProvider and provided for convenience.
JComboBox           | JComboBoxSelectedIndexProvider            | Integer               | Provides the return value of JComboBox#getSelectedIndex().
JComboBox           | JComboBoxSelectedValueProvider            | Object                | Provides the return value of JComboBox#getSelectedItem() after transforming it.
JEditorPane         | JEditorPaneTextProvider                   | String                | Same as JTextComponentTextProvider and provided for convenience.
JFormattedTextField | JFormattedTextFieldLastValidValueProvider | Object                | Provides the return value of JFormattedTextField#getValue() after transforming it.
JFormattedTextField | JFormattedTextFieldTextProvider           | String                | Same as JTextComponentTextProvider and provided for convenience.
JFormattedTextField | JFormattedTextFieldValueProvider          | Object                | Uses the formatted textfield's formatter to parse the current text and transforms the parsed object before returning it.
JList               | JListSelectedIndexProvider                | Integer               | Provides the return value of JList#getSelectedIndex().
JList               | JListSelectedIndicesProvider              | Collection\<Integer\> | Provides the return values of JList#getSelectedIndices() in a collection.
JList               | JListSelectedValueProvider                | Object                | Provides the return value of JList#getSelectedValue() after transforming it.
JList               | JListSelectedValuesProvider               | Collection\<Object\>  | Provides the return values of JList#getSelectedValues() after transforming them, in a collection.
JPasswordField      | JPasswordFieldPasswordProvider            | char[]                | Provides the return value of JPasswordField#getPassword().
JRadioButton        | JRadioButtonValueProvider                 | Boolean               | Same as JToggleButtonValueProvider and provided for convenience.
JSlider             | JSliderValueProvider                      | Integer               | Provides the return value of JSlider#getValue().
JSpinner            | JSpinnerEditorTextProvider                | String                | Provides the text of the text editor in the spinner.
JSpinner            | JSpinnerEditorValueProvider               | Object                | Uses the formatted textfield's formatter inside the spinner to parse the current text in the spinner and transforms the parsed object before returning it.
JSpinner            | JSpinnerModelValueProvider                | \<DPO\>               | Provides the return value of JSpinner#getValue() after transforming it.
JTable              | JTableComboBoxEditorSelectedIndexProvider | Integer               | Provides the selected index of the combobox editor for a specific cell.
JTable              | JTableComboBoxEditorSelectedValueProvider | Object                | Provides the selected value of the combobox editor for a specific cell, after transforming the value.
JTable              | JTableTextEditorTextProvider              | String                | Provides the text of the text editor for a specific cell.
JTable              | JTableTextEditorValueProvider             | Object                | Uses the formatted textfield's formatter inside editor of a specific cell to parse the current text in the editor and transforms the parsed object before returning it.
JTextArea           | JTextAreaTextProvider                     | String                | Same as JTextComponentTextProvider and provided for convenience.
JTextComponent      | JTextComponentTextProvider                | String                | Provides the return value of JTextComponent#getText().
JTextField          | JTextFieldTextProvider                    | String                | Same as JTextComponentTextProvider and provided for convenience.
JTextPane           | JTextPaneTextProvider                     | String                | Same as JTextComponentTextProvider and provided for convenience.
JToggleButton       | JToggleButtonValueProvider                | Boolean               | Provides the return value of JToggleButton#isSelected().

## Rules

Rules validate the data from the data providers and produce results.

Here is a list of all concrete rules available in the validationframework-core and validationframework-swing modules:

Rule                                 | Input                 | Output  | Description
-------------------------------------|-----------------------|---------|--------------------------------------
AggregationRule                      | Collection\<RI\>      | \<RO\>  |
AndBooleanRule                       | Collection\<Boolean\> | Boolean | 
AndCompositeBooleanRule              | \<RI\>                | Boolean |
JFormattedTextFieldFormatterRule     | String                | Boolean |
JSpinnerFormatterRule                | String                | Boolean |
NegateBooleanRule                    | \<RI\>                | Boolean | Negates the boolean result of another rule.
NotNullBooleanRule                   | Object                | Boolean |
NullBooleanRule                      | Object                | Boolean |
NumberEqualToRule                    | Number                | Boolean |
NumberGreaterThanOrEqualToRule       | Number                | Boolean |
NumberGreaterThanRule                | Number                | Boolean |
NumberLessThanOrEqualToRule          | Number                | Boolean |
NumberLessThanRule                   | Number                | Boolean |
OrBooleanRule                        | Collection\<Boolean\> | Boolean |
OrCompositeBooleanRule               | \<RI\>                | Boolean |
StringLengthEqualToRule              | String                | Boolean |
StringLengthGreaterThanOrEqualToRule | String                | Boolean |
StringLengthGreaterThanRule          | String                | Boolean |
StringLengthLessThanOrEqualToRule    | String                | Boolean |
StringLengthLessThanRule             | String                | Boolean |
StringRegexRule                      | String                | Boolean |
TransformerRule                      | \<RI\>                | \<RO\>  |

## Result handlers

Result handlers process the results of the rules.

Here is a list of all concrete result handlers available in the validationframework-core and validationframework-swing modules:

Result handler                            | Input   | Description
------------------------------------------|---------|------------
CellIconBooleanFeedback                   | Boolean |
ComponentDisablingBooleanResultHandler    | Boolean |
ComponentEnablingBooleanResultHandler     | Boolean |
ComponentInvisibilityBooleanResultHandler | Boolean |
ComponentVisibilityBooleanResultHandler   | Boolean |
CompositeResultHandler                    | \<RHI\> |
IconBooleanFeedback                       | Boolean |
PrintStreamResultHandler                  | \<RHI\> |
ResultCollector                           | \<RHI\> |
TabIconBooleanFeedback                    | Boolean |

## Validators

Validators glue all triggers, data providers, rules and result handlers together.

Here is a list of all concrete validators available in the validationframework-core module:

Validator                  | Data provider output | Rule input | Rule output | Result handler input | Description
---------------------------|----------------------|------------|-------------|----------------------|-----------
AndSimpleValidator         | \<DPO\>              | \<DPO\>    | Boolean     | Boolean              | Upon any trigger, each data provider will be used, each piece of data retrieved will be checked against all rules, all boolean results will be combined using the AND operator, and the combined result will be processed by all result handlers.
DefaultMappableValidator   | \<DPO\>              | \<DPO\>    | \<RO\>      | \<RO\>               | Upon any trigger, each data provider mapped to the initiated trigger will be used, each piece of data retrieved will be checked against each rule mapped to the data providers, each result will be processed by all result handlers mapped to the rules.
DefaultSimpleValidator     | \<DPO\>              | \<DPO\>    | \<RO\>      | \<RO\>               | Upon any trigger, each data providers will be used, each piece of data retrieved will be checked against each rule, each result will be processed by each result handler.
OrSimpleValidator          | \<DPO\>              | \<DPO\>    | Boolean     | Boolean              | Upon any trigger, all data providers will be used, all retrieved data will be checked against all rules, all boolean results will be combined using the AND operator, and the combined result will be processed by all result handlers.
ResultAggregationValidator | \<DPO\>              | \<DPO\>    | \<RO\>      | \<RHI\>              | Upon any trigger, all data providers will be used, all retrieved data will be checked against all rules, all results will be combined using a specified aggregator (transformer), and the aggregated result will be processed by all result handlers.
ResultCollectorValidator   | \<DPO\>              | \<DPO\>    | \<RO\>      | \<RO\>               | Upon any trigger and any result produced by the rules collected from other validators, all data providers will used (including the result collectors giving the results from the other validators), all provided data will be gather into a collection and passed to all the rules, all results will be processed by all result handlers.
GeneralValidator           | \<DPO\>              | \<RI\>     | \<RO\>      | \<RHI\>              | All-purpose validator doing all the above and allowing to transform the data providers output, rules input, rules output and results handler input.

## Transformers

Transformers can be used in some data providers, rules, result handlers and validators to convert or aggregate the manipulated data.

Here is a list of all concrete transformers available in the validationframework-core module:

Transformer          | Input                 | Output  | Description
---------------------|-----------------------|---------|------------------------------------------------------
AndBooleanAggregator | Collection\<Boolean\> | Boolean | Performs the AND operation with all input booleans of the collection.
CastTranformer       | \<I\>                 | \<O\>   | Casts the input of type \<I\> to \<O\>.
OrBooleanAggregator  | Collection\<Boolean\> | Boolean | Performs the OR operation with all input booleans of the collection.
ToStringTransformer  | \<I\>                 | String  | Uses the toString() method of the input object of type \<I\>.