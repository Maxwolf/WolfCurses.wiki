# InputForm(*T*).OnInputBufferReturned Method 
 

Fired when the game Windows current state is not null and input buffer does not match any known command.

**Namespace:**&nbsp;<a href="N_WolfCurses_Form_Input">WolfCurses.Form.Input</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public override void OnInputBufferReturned(
	string input
)
```


#### Parameters
&nbsp;<dl><dt>input</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Contents of the input buffer which didn't match any known command in parent game Windows.</dd></dl>

#### Implements
<a href="M_WolfCurses_Form_IForm_OnInputBufferReturned">IForm.OnInputBufferReturned(String)</a><br />

## Version Information


#### Wolf Curses
Supported in: 0.1<br />

## See Also


#### Reference
<a href="T_WolfCurses_Form_Input_InputForm_1">InputForm(T) Class</a><br /><a href="N_WolfCurses_Form_Input">WolfCurses.Form.Input Namespace</a><br />