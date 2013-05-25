TODO

# Quick reference

## Triggers

Here is a list of all triggers available in the validationframework-core and validationframework-swing modules:

Component class     | Trigger class                             | Description
--------------------|-------------------------------------------|---------------------------------------------
-                   | ManualTrigger                             | Triggered upon call to fireTriggerEvent()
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

Here is a list of all data providers available in the validationframework-core and validationframework-swing modules:

Component class     | Data provider class                       | Description
--------------------|-------------------------------------------|---------------------------------------------
ButtonGroup         | ButtonGroupSelectedIndexProvider          | Gets the index of the selected checkbox, radio button or toggle button in the button group
ButtonGroup         | ButtonGroupSelectedButtonModelProvider    | Gets the model of the selected checkbox, radio button or toggle button in the button group
JCheckBox           | JCheckBoxValueProvider                    | Same as JToggleButtonValueProvider and provided for convenience 
JComboBox           | JComboBoxSelectedIndexProvider            | Gets the selected index of the combobox
JComboBox           | JComboBoxSelectedValueProvider            | Gets the selected value of the combobox
JEditorPane         | JEditorPaneTextProvider                   | Same as JTextComponentTextProvider and provided for convenience
JFormattedTextField | JFormattedTextFieldLastValidValueProvider | Gets the result of JFormattedTextField#getValue()
JFormattedTextField | JFormattedTextFieldTextProvider           | Same as JTextComponentTextProvider and provided for convenience
JFormattedTextField | JFormattedTextFieldValueProvider          |
JList               | JListSelectedIndexProvider                |
JList               | JListSelectedIndicesProvider              |
JList               | JListSelectedValueProvider                |
JList               | JListSelectedValuesProvider               |
JPasswordField      | JPasswordFieldPasswordProvider            |
JRadioButton        | JRadioButtonValueProvider                 | Same as JToggleButtonValueProvider and provided for convenience 
JSlider             | JSliderValueProvider                      |
JSpinner            | JSpinnerEditorTextProvider                |
JSpinner            | JSpinnerEditorValueProvider               |
JSpinner            | JSpinnerModelValueProvider                |
JTable              | JTableComboBoxEditorSelectedIndexProvider |
JTable              | JTableComboBoxEditorSelectedValueProvider |
JTable              | JTableTextEditorTextProvider              |
JTable              | JTableTextEditorValueProvider             |
JTextArea           | JTextAreaTextProvider                     | Same as JTextComponentTextProvider and provided for convenience
JTextComponent      | JTextComponentTextProvider                | Gets the result of JTextComponent#getText()
JTextField          | JTextFieldTextProvider                    | Same as JTextComponentTextProvider and provided for convenience
JTextPane           | JTextPaneTextProvider                     | Same as JTextComponentTextProvider and provided for convenience
JToggleButton       | JToggleButtonValueProvider                | Gets the result of JToggleButton#isSelected()

## Rules

Here is a list of all rules available:

Component class | Rule class | Description
----------------|------------|------------

TODO

## Result handlers

Here is a list of all result handlers available:

TODO