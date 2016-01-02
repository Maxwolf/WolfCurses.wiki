# FormFactory.CreateStateFromType Method 
 

Creates and adds the specified type of state to currently active game Windows.

**Namespace:**&nbsp;<a href="N_WolfCurses_Form">WolfCurses.Form</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public IForm CreateStateFromType(
	Type stateType,
	IWindow activeMode
)
```


#### Parameters
&nbsp;<dl><dt>stateType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Role object that is the actual type of state that needs created.</dd><dt>activeMode</dt><dd>Type: <a href="T_WolfCurses_IWindow">WolfCurses.IWindow</a><br />Current active game Windows passed to factory so no need to call game simulation singleton.</dd></dl>

#### Return Value
Type: <a href="T_WolfCurses_Form_IForm">IForm</a><br />Created state instance from reference types build on startup.

## Version Information


#### Wolf Curses
Supported in: 0.1<br />

## See Also


#### Reference
<a href="T_WolfCurses_Form_FormFactory">FormFactory Class</a><br /><a href="N_WolfCurses_Form">WolfCurses.Form Namespace</a><br />