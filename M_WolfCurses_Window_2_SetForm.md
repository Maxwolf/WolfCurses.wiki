# Window(*TCommands*, *TData*).SetForm Method 
 

Creates and adds the specified type of state to currently active game Windows.

**Namespace:**&nbsp;<a href="N_WolfCurses">WolfCurses</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void SetForm(
	Type stateType
)
```


#### Parameters
&nbsp;<dl><dt>stateType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />The state Type.</dd></dl>

#### Implements
<a href="M_WolfCurses_IWindow_SetForm">IWindow.SetForm(Type)</a><br />

## Remarks
If Windows does not support given state, an argument exception will be thrown!

## Version Information


#### Wolf Curses
Supported in: 0.1<br />

## See Also


#### Reference
<a href="T_WolfCurses_Window_2">Window(TCommands, TData) Class</a><br /><a href="N_WolfCurses">WolfCurses Namespace</a><br />