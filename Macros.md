## Notes on Macros
### The Macro recorder
The macro recorder is an excellent tool to quickly and easily capture simple functions within Solidworks without the need for any coding. While the macro recorder is an excellent tool, it has several key drawbacks:
1. Can't record certain actions
2. Can’t implement logic
3. No way to include user input
Recorded code is poorly formatted
***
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
***
## LabelWizard
* This project is designed to create a nicely formatted label for inscribing or use in 3D printed parts without supports.
