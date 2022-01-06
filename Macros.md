## Notes on Macros
### API Object Model
* Declaration - e.g. `Dim swApp as Object`
* Assignment -e.g. `Set swApp - Application.SldWorks`
    * Assignments happen in `sub main()`
* Example API call: `swApp.SendMsgToUser "Hello World!"`
### Programming
* Using a `_` character wraps code to next line
* If returning the return value, parameters are wrapped in `()`, otherwise no parentheses
* `Empty` is a null character, passed as 0 or "" depending on the type needed
* Not equal character is `<>` e.g. `a <> b`
* Comments are started by a `'` character, e.g. `'this is a comment`
* Declaring a variable:
    * E.g. `Dim varName as Integer`
    * Variables are declared before `sub main()`
    * Assignments happen in `sub main()`
        * E.g. `varName = 10`
* `msgBox` - message box
    * Useful for showing warnings
    * Parameters
        * `Prompt` - text of the msgbox
        * `VbMsgBoxStyle` - message box style

## LabelWizard
* This project is designed to create a nicely formatted label for inscribing or use in 3D printed parts without supports.
