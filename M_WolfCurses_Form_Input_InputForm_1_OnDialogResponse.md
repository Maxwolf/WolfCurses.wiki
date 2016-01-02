# InputForm(*T*).OnDialogResponse Method 
 

Fired when the dialog receives favorable input and determines a response based on this. From this method it is common to attach another state, or remove the current state based on the response.

**Namespace:**&nbsp;<a href="N_WolfCurses_Form_Input">WolfCurses.Form.Input</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
protected abstract void OnDialogResponse(
	DialogResponse reponse
)
```


#### Parameters
&nbsp;<dl><dt>reponse</dt><dd>Type: <a href="T_WolfCurses_Form_Input_DialogResponse">WolfCurses.Form.Input.DialogResponse</a><br />The response the dialog parsed from simulation input buffer.</dd></dl>

## Version Information


#### Wolf Curses
Supported in: 0.1<br />

## See Also


#### Reference
<a href="T_WolfCurses_Form_Input_InputForm_1">InputForm(T) Class</a><br /><a href="N_WolfCurses_Form_Input">WolfCurses.Form.Input Namespace</a><br />