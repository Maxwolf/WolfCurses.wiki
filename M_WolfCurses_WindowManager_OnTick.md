# WindowManager.OnTick Method 
 

Called when the simulation is ticked by underlying operating system, game engine, or potato. Each of these system ticks is called at unpredictable rates, however if not a system tick that means the simulation has processed enough of them to fire off event for fixed interval that is set in the core simulation by constant in milliseconds.

**Namespace:**&nbsp;<a href="N_WolfCurses">WolfCurses</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public override void OnTick(
	bool systemTick,
	bool skipDay = false
)
```


#### Parameters
&nbsp;<dl><dt>systemTick</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />TRUE if ticked unpredictably by underlying operating system, game engine, or potato. FALSE if pulsed by game simulation at fixed interval.</dd><dt>skipDay (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if the simulation has force ticked without advancing time or down the trail. Used by special events that want to simulate passage of time without actually any actual time moving by.</dd></dl>

#### Implements
<a href="M_WolfCurses_ITick_OnTick">ITick.OnTick(Boolean, Boolean)</a><br />

## Remarks
Default is one second or 1000ms.

## Version Information


#### Wolf Curses
Supported in: 0.1<br />

## See Also


#### Reference
<a href="T_WolfCurses_WindowManager">WindowManager Class</a><br /><a href="N_WolfCurses">WolfCurses Namespace</a><br />