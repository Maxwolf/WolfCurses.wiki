# Window(*TCommands*, *TData*).AcceptsInput Property 
 

Determines if user input is currently allowed to be typed and filled into the input buffer.

**Namespace:**&nbsp;<a href="N_WolfCurses">WolfCurses</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public virtual bool AcceptsInput { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

#### Implements
<a href="P_WolfCurses_IWindow_AcceptsInput">IWindow.AcceptsInput</a><br />

## Remarks
Default is FALSE. Setting to TRUE allows characters and input buffer to be read when submitted.

## Version Information


#### Wolf Curses
Supported in: 0.1<br />

## See Also


#### Reference
<a href="T_WolfCurses_Window_2">Window(TCommands, TData) Class</a><br /><a href="N_WolfCurses">WolfCurses Namespace</a><br />