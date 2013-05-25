TODO

# Quick reference

## Triggers

Here is a list of all triggers available:

Component type      | Trigger class                             | Description                               | Module
--------------------|-------------------------------------------|-------------------------------------------|------- 
-                   | ManualTrigger                             | Triggered upon call to fireTriggerEvent() | validationframework-core
Component           | ComponentPropertyChangeTrigger            | Triggered whenever any of the specified component property is changed | validationframework-swing
JComponent          | JComponentFocusGainedTrigger              | Triggered whenever the component gains the focus | validationframework-swing
JComponent          | JComponentFocusLostTrigger                | Triggered whenever the component loses the focus | validationframework-swing
JButton             | JButtonActionTrigger                      | Triggered whenever the button is actioned | validationframework-swing
JCheckBox           | JCheckBoxModelChangedTrigger              | Same as JToggleButtonModelChangedTrigger and provided for convenience | validationframework-swing
JComboBox           | JComboBoxCanceledTrigger                  | Triggered whenever the combobox is closed by cancelation | validationframework-swing
JComboBox           | JComboBoxClosedTrigger                    | Triggered whenever the combobox is closed without cancelation | validationframework-swing
JComboBox           | JComboBoxModelChangedTrigger              | Triggered whenever the combobox value changes | validationframework-swing
JComboBox           | JComboBoxOpenedTrigger                    | Triggered whenever the combobox is opened | validationframework-swing
JEditorPane         | JEditorPaneDocumentChangedTrigger         | Same as JTextComponentDocumentChangedTrigger and provided for convenience | validationframework-swing
JFormattedTextField | JFormattedTextFieldDocumentChangedTrigger | Same as JTextComponentDocumentChangedTrigger and provided for convenience | validationframework-swing
JFormattedTextField | JFormattedTextFieldFocusGainedTrigger     | Same as JComponentFocusGainedTrigger and provided for convenience | validationframework-swing
JFormattedTextField | JFormattedTextFieldFocusLostTrigger       | Same as JComponentFocusLostTrigger and provided for convenience | validationframework-swing
JList               | JListModelChangedTrigger                  | Triggered whenever the content of the list changes | validationframework-swing
JList               | JListSelectionChangedTrigger              | Triggered whenever the selection in the list changes | validationframework-swing
JPasswordField      | JPasswordFieldDocumentChangedTrigger      | Same as JTextComponentDocumentChangedTrigger and provided for convenience | validationframework-swing
JRadioButton        | JRadioButtonModelChangedTrigger           | Same as JToggleButtonModelChangedTrigger and provided for convenience | validationframework-swing
JSlider             | JSliderModelChangedTrigger                | Triggered whenever the slider value changes | validationframework-swing
JSpinner            | JSpinnerEditorModelChangedTrigger         | Triggered whenever the content of the text editor in the spinner changes | validationframework-swing
JSpinner            | JSpinnerModelChangedTrigger               | Triggered whenever the value of the spinner changes | validationframework-swing
JTable              | JTableComboBoxEditorModelChangedTrigger   | Triggered whenever the value of combobox editor for a specified cell in the table changes | validationframework-swing
JTable              | JTableTextEditorModelChangedTrigger       | Triggered whenever the content of the text editor for a specified cell in the table changes | validationframework-swing
JTextArea           | JTextAreaDocumentChangedTrigger           | Same as JTextComponentDocumentChangedTrigger and provided for convenience | validationframework-swing
JTextComponent      | JTextComponentDocumentChangedTrigger      | Triggered whenever the content of the text component changes | validationframework-swing
JTextField          | JTextFieldDocumentChangedTrigger          | Same as JTextComponentDocumentChangedTrigger and provided for convenience | validationframework-swing
JTextField          | JTextFieldFocusGainedTrigger              | Same as JComponentFocusGainedTrigger and provided for convenience | validationframework-swing
JTextField          | JTextFieldFocusLostTrigger                | Same as JComponentFocusLostTrigger and provided for convenience | validationframework-swing
JTextPane           | JTextPaneDocumentChangedTrigger           | Same as JTextComponentDocumentChangedTrigger and provided for convenience | validationframework-swing
JToggleButton       | JToggleButtonModelChangedTrigger          | Triggered whenever the toggle button is selected/de-selected | validationframework-swing

## Data providers

Here is a list of all data providers available:

Component type      | Data provider class                       | Description
--------------------|-------------------------------------------|------------
ButtonGroup         | ButtonGroupSelectedIndexProvider          |
ButtonGroup         | ButtonGroupSelectedButtonModelProvider    |
JCheckBox           | JCheckBoxValueProvider                    |
JComboBox           | JComboBoxSelectedIndexProvider            |
JComboBox           | JComboBoxSelectedValueProvider            |
JEditorPane         | JEditorPaneTextProvider                   |
JFormattedTextField | JFormattedTextFieldLastValidValueProvider |
JFormattedTextField | JFormattedTextFieldTextProvider           |
JFormattedTextField | JFormattedTextFieldValueProvider          |
JList               | JListSelectedIndexProvider                |
JList               | JListSelectedIndicesProvider              |
JList               | JListSelectedValueProvider                |
JList               | JListSelectedValuesProvider               |
JPasswordField      | JPasswordFieldPasswordProvider            |
JRadioButton        | JRadioButtonValueProvider                 |
JSlider             | JSliderValueProvider                      |
JSpinner            | JSpinnerEditorTextProvider                |
JSpinner            | JSpinnerEditorValueProvider               |
JSpinner            | JSpinnerModelValueProvider                |
JTable              | JTableComboBoxEditorSelectedIndexProvider |
JTable              | JTableComboBoxEditorSelectedValueProvider |
JTable              | JTableTextEditorTextProvider              |
JTable              | JTableTextEditorValueProvider             |
JTextArea           | JTextAreaTextProvider                     |
JTextComponent      | JTextComponentTextProvider                |
JTextField          | JTextFieldTextProvider                    |
JTextPane           | JTextPaneTextProvider                     |
JToggleButton       | JToggleButtonValueProvider                |

## Rules

Here is a list of all rules available:

Component type | Rule class | Description
---------------|------------|------------

TODO

## Result handlers

Here is a list of all result handlers available:

TODO