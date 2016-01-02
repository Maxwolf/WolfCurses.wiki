# Window(*TCommands*, *TData*).AddCommand Method 
 

Adds a new game menu selection with description pulled from attribute on input enumeration. This override is not meant for menu selections where you want to manually specify the description of the menu item, this way it will be pulled from enum description attribute.

**Namespace:**&nbsp;<a href="N_WolfCurses">WolfCurses</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
protected void AddCommand(
	Action action,
	TCommands command
)
```


#### Parameters
&nbsp;<dl><dt>action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />Method that will be run when the choice is made.</dd><dt>command</dt><dd>Type: <a href="T_WolfCurses_Window_2">*TCommands*</a><br />Associated input that will trigger the respective action in the active game Windows.</dd></dl>

## Version Information


#### Wolf Curses
Supported in: 0.1<br />

## See Also


#### Reference
<a href="T_WolfCurses_Window_2">Window(TCommands, TData) Class</a><br /><a href="N_WolfCurses">WolfCurses Namespace</a><br />