# IWindow Interface
 

Underlying game Windows interface, used by base simulation to keep track of what data should currently have control over the simulation details. Only top most game Windows will ever be ticked.

**Namespace:**&nbsp;<a href="N_WolfCurses">WolfCurses</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public interface IWindow : IComparer<IWindow>, 
	IComparable<IWindow>, ITick
```

The IWindow type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_IWindow_AcceptsInput">AcceptsInput</a></td><td>
Determines if user input is currently allowed to be typed and filled into the input buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_IWindow_CurrentForm">CurrentForm</a></td><td>
Holds the current state which this Windows is in, a Windows will cycle through available states until it is finished and then detach.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_IWindow_ShouldRemoveMode">ShouldRemoveMode</a></td><td>
Determines if the game Windows should not be ticked if it is active but instead removed. The Windows when set to being removed will not actually be removed until the simulation attempts to tick it and realizes that this is set to true and then it will be removed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_IWindow_UserData">UserData</a></td><td>
Intended to be overridden in abstract class by generics to provide method to return object that contains all the data for parent game Windows.</td></tr></table>&nbsp;
<a href="#iwindow-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_IWindow_ClearForm">ClearForm</a></td><td>
Removes the current state from the active game Windows.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xh5ks3b3" target="_blank">Compare</a></td><td>
Compares two objects and returns a value indicating whether one is less than, equal to, or greater than the other.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a>(IWindow).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">CompareTo</a></td><td>
Compares the current object with another object of the same type.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(IWindow).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_IWindow_OnRenderWindow">OnRenderWindow</a></td><td>
Grabs the text user interface string that will be used for debugging on console application.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_ITick_OnTick">OnTick</a></td><td>
Called when the simulation is ticked by underlying operating system, game engine, or potato. Each of these system ticks is called at unpredictable rates, however if not a system tick that means the simulation has processed enough of them to fire off event for fixed interval that is set in the core simulation by constant in milliseconds.
 (Inherited from <a href="T_WolfCurses_ITick">ITick</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_IWindow_OnWindowActivate">OnWindowActivate</a></td><td>
Called when the Windows manager in simulation makes this Windows the currently active game Windows. Depending on order of modes this might not get called until the Windows is actually ticked by the simulation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_IWindow_OnWindowAdded">OnWindowAdded</a></td><td>
Fired when the simulation adds a game Windows that is not this Windows. Used to execute code in other modes that are not the active Windows anymore one last time.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_IWindow_OnWindowPostCreate">OnWindowPostCreate</a></td><td>
Called after the Windows has been added to list of modes and made active.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_IWindow_RemoveWindowNextTick">RemoveWindowNextTick</a></td><td>
Sets the flag for this game Windows to be removed the next time it is ticked by the simulation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_IWindow_SendCommand">SendCommand</a></td><td>
Intended to be used by base simulation to pass along the input buffer after the user has typed several characters into the input buffer. This is used when allowing the user to input custom strings like names for their party members.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_IWindow_SetForm">SetForm</a></td><td>
Creates and adds the specified type of state to currently active game Windows.</td></tr></table>&nbsp;
<a href="#iwindow-interface">Back to Top</a>

## Version Information


#### Wolf Curses
Supported in: 0.1<br />

## See Also


#### Reference
<a href="N_WolfCurses">WolfCurses Namespace</a><br />