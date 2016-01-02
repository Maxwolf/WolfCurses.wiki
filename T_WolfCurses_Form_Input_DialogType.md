# DialogType Enumeration
 

Determines what type of dialog this will be, as in should it just display a message and wait for any input before firing response method.

**Namespace:**&nbsp;<a href="N_WolfCurses_Form_Input">WolfCurses.Form.Input</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public enum DialogType
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:WolfCurses.Form.Input.DialogType.Prompt">**Prompt**</td><td>1</td><td>Dialog will only display the message prompt and not ask for any input and instead ask the user to press RETURN KEY to continue. Used when you need to just tell the user something like a pop-up.</td></tr><tr><td /><td target="F:WolfCurses.Form.Input.DialogType.YesNo">**YesNo**</td><td>2</td><td>Dialog will accept only YES or NO answer and nothing else, if the user enters invalid data then it will be ignored until a valid response is given by the user.c</td></tr><tr><td /><td target="F:WolfCurses.Form.Input.DialogType.Custom">**Custom**</td><td>3</td><td>Dialog will accept either YES or NO response, if neither are received then it will process it as a cancel or continue method. Up to implementation to deal with it at this point.</td></tr></table>

## Version Information


#### Wolf Curses
Supported in: 0.1<br />

## See Also


#### Reference
<a href="N_WolfCurses_Form_Input">WolfCurses.Form.Input Namespace</a><br />