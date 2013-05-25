TODO

# Quick reference

## Triggers

Here is a list of all concrete triggers available in the validationframework-core and validationframework-swing modules:

Component           | Trigger                                   | Description
--------------------|-------------------------------------------|---------------------------------------------
-                   | ManualTrigger                             | Triggered upon call to fireTriggerEvent()
-                   | ResultCollector                           | Triggered whenever it processes the result of another validator
Component           | ComponentPropertyChangeTrigger            | Triggered whenever any of the specified component property is changed
JComponent          | JComponentFocusGainedTrigger              | Triggered whenever the component gains the focus
JComponent          | JComponentFocusLostTrigger                | Triggered whenever the component loses the focus
JButton             | JButtonActionTrigger                      | Triggered whenever the button is actioned
JCheckBox           | JCheckBoxModelChangedTrigger              | Same as JToggleButtonModelChangedTrigger and provided for convenience
JComboBox           | JComboBoxCanceledTrigger                  | Triggered whenever the combobox is closed by cancelation
JComboBox           | JComboBoxClosedTrigger                    | Triggered whenever the combobox is closed without cancelation
JComboBox           | JComboBoxModelChangedTrigger              | Triggered whenever the combobox value changes
JComboBox           | JComboBoxOpenedTrigger                    | Triggered whenever the combobox is opened
JEditorPane         | JEditorPaneDocumentChangedTrigger         | Same as JTextComponentDocumentChangedTrigger and provided for convenience
JFormattedTextField | JFormattedTextFieldDocumentChangedTrigger | Same as JTextComponentDocumentChangedTrigger and provided for convenience
JFormattedTextField | JFormattedTextFieldFocusGainedTrigger     | Same as JComponentFocusGainedTrigger and provided for convenience
JFormattedTextField | JFormattedTextFieldFocusLostTrigger       | Same as JComponentFocusLostTrigger and provided for convenience
JList               | JListModelChangedTrigger                  | Triggered whenever the content of the list changes
JList               | JListSelectionChangedTrigger              | Triggered whenever the selection in the list changes
JPasswordField      | JPasswordFieldDocumentChangedTrigger      | Same as JTextComponentDocumentChangedTrigger and provided for convenience
JRadioButton        | JRadioButtonModelChangedTrigger           | Same as JToggleButtonModelChangedTrigger and provided for convenience
JSlider             | JSliderModelChangedTrigger                | Triggered whenever the slider value changes
JSpinner            | JSpinnerEditorModelChangedTrigger         | Triggered whenever the content of the text editor in the spinner changes
JSpinner            | JSpinnerModelChangedTrigger               | Triggered whenever the value of the spinner changes
JTable              | JTableComboBoxEditorModelChangedTrigger   | Triggered whenever the value of combobox editor for a specified cell in the table changes
JTable              | JTableTextEditorModelChangedTrigger       | Triggered whenever the content of the text editor for a specified cell in the table changes
JTextArea           | JTextAreaDocumentChangedTrigger           | Same as JTextComponentDocumentChangedTrigger and provided for convenience
JTextComponent      | JTextComponentDocumentChangedTrigger      | Triggered whenever the content of the text component changes
JTextField          | JTextFieldDocumentChangedTrigger          | Same as JTextComponentDocumentChangedTrigger and provided for convenience
JTextField          | JTextFieldFocusGainedTrigger              | Same as JComponentFocusGainedTrigger and provided for convenience
JTextField          | JTextFieldFocusLostTrigger                | Same as JComponentFocusLostTrigger and provided for convenience
JTextPane           | JTextPaneDocumentChangedTrigger           | Same as JTextComponentDocumentChangedTrigger and provided for convenience
JToggleButton       | JToggleButtonModelChangedTrigger          | Triggered whenever the toggle button is selected/de-selected

## Data providers

Here is a list of all concrete data providers available in the validationframework-core and validationframework-swing modules:

Component           | Data provider                             | Output                | Description
--------------------|-------------------------------------------|-----------------------|---------------------
-                   | ResultCollector                           | \<RHI\>               | Gets the result of another validator
ButtonGroup         | ButtonGroupSelectedIndexProvider          | Integer               | Gets the index of the selected checkbox, radio button or toggle button in the button group
ButtonGroup         | ButtonGroupSelectedButtonModelProvider    | ButtonModel           | Gets the model of the selected checkbox, radio button or toggle button in the button group
JCheckBox           | JCheckBoxValueProvider                    | Boolean               | Same as JToggleButtonValueProvider and provided for convenience 
JComboBox           | JComboBoxSelectedIndexProvider            | Integer               | Gets the selected index of the combobox
JComboBox           | JComboBoxSelectedValueProvider            | Object                | Gets the selected value of the combobox
JEditorPane         | JEditorPaneTextProvider                   | String                | Same as JTextComponentTextProvider and provided for convenience
JFormattedTextField | JFormattedTextFieldLastValidValueProvider | Object                | Gets the result of JFormattedTextField#getValue()
JFormattedTextField | JFormattedTextFieldTextProvider           | String                | Same as JTextComponentTextProvider and provided for convenience
JFormattedTextField | JFormattedTextFieldValueProvider          | Object                |
JList               | JListSelectedIndexProvider                | Integer               |
JList               | JListSelectedIndicesProvider              | Collection\<Integer\> |
JList               | JListSelectedValueProvider                | Object                |
JList               | JListSelectedValuesProvider               | Collection\<Object\>  |
JPasswordField      | JPasswordFieldPasswordProvider            | char[]                |
JRadioButton        | JRadioButtonValueProvider                 | Boolean               | Same as JToggleButtonValueProvider and provided for convenience 
JSlider             | JSliderValueProvider                      | Integer               |
JSpinner            | JSpinnerEditorTextProvider                | String                |
JSpinner            | JSpinnerEditorValueProvider               | Object                |
JSpinner            | JSpinnerModelValueProvider                | \<DPO\>               |
JTable              | JTableComboBoxEditorSelectedIndexProvider | Integer               |
JTable              | JTableComboBoxEditorSelectedValueProvider | Object                |
JTable              | JTableTextEditorTextProvider              | String                |
JTable              | JTableTextEditorValueProvider             | Object                |
JTextArea           | JTextAreaTextProvider                     | String                | Same as JTextComponentTextProvider and provided for convenience
JTextComponent      | JTextComponentTextProvider                | String                | Gets the result of JTextComponent#getText()
JTextField          | JTextFieldTextProvider                    | String                | Same as JTextComponentTextProvider and provided for convenience
JTextPane           | JTextPaneTextProvider                     | String                | Same as JTextComponentTextProvider and provided for convenience
JToggleButton       | JToggleButtonValueProvider                | Boolean               | Gets the result of JToggleButton#isSelected()

## Rules

Here is a list of all concrete rules available in the validationframework-core and validationframework-swing modules:

Rule                                 | Input                 | Output  | Description
-------------------------------------|-----------------------|---------|------------
AggregationRule                      | Collection\<RI\>      | \<RO\>  |
AndBooleanRule                       | Collection\<Boolean\> | Boolean | 
AndCompositeBooleanRule              | \<RI\>                | Boolean |
JFormattedTextFieldFormatterRule     | String                | Boolean |
JSpinnerFormatterRule                | String                | Boolean |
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

## Transformers

Here is a list of all concrete transformers available in the validationframework-core module:

Transformer          | Input                 | Output  | Description
---------------------|-----------------------|---------|------------
AndBooleanAggregator | Collection\<Boolean\> | Boolean | Performs the AND operation on all input booleans of the collection
CastTranformer       | \<I\>                 | \<O\>   | Casts the input to \<O\>
OrBooleanAggregator  | Collection\<Boolean\> | Boolean | Performs the OR operation on all input booleans of the collection