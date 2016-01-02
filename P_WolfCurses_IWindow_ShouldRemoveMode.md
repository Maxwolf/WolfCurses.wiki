# IWindow.ShouldRemoveMode Property 
 

Determines if the game Windows should not be ticked if it is active but instead removed. The Windows when set to being removed will not actually be removed until the simulation attempts to tick it and realizes that this is set to true and then it will be removed.

**Namespace:**&nbsp;<a href="N_WolfCurses">WolfCurses</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
bool ShouldRemoveMode { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Version Information


#### Wolf Curses
Supported in: 0.1<br />

## See Also


#### Reference
<a href="T_WolfCurses_IWindow">IWindow Interface</a><br /><a href="N_WolfCurses">WolfCurses Namespace</a><br />