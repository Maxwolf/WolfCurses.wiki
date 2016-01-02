# WindowManager Class
 

Builds up a list of game modes and their states using reflection and attributes. Contains methods to add game modes to running simulation. Can also remove modes and modify them further with states.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_WolfCurses_Module">WolfCurses.Module</a><br />&nbsp;&nbsp;&nbsp;&nbsp;WolfCurses.WindowManager<br />
**Namespace:**&nbsp;<a href="N_WolfCurses">WolfCurses</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public sealed class WindowManager : Module
```

The WindowManager type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_WindowManager__ctor">WindowManager</a></td><td>
Initializes a new instance of the WindowManager class. Initializes a new instance of the ModuleProduct class.</td></tr></table>&nbsp;
<a href="#windowmanager-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_WindowManager_FocusedWindow">FocusedWindow</a></td><td>
References the current active game Windows, or the last attached game Windows in the simulation.</td></tr></table>&nbsp;
<a href="#windowmanager-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_WindowManager_Add">Add</a></td><td>
Creates and adds the specified game Windows to the simulation if it does not already exist in the list of modes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_WindowManager_Clear">Clear</a></td><td>
Removes every window and form from the simulation and makes it a blank slate. Use with caution, if there is an operation in progress, or waiting for user input this will not respect that and just forcefully destroy everything.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_WindowManager_CreateStateFromType">CreateStateFromType</a></td><td>
Creates and adds the specified type of state to currently active game Windows.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_WindowManager_Destroy">Destroy</a></td><td>
Fired when the simulation is closing and needs to clear out any data structures that it created so the program can exit cleanly.
 (Overrides <a href="M_WolfCurses_Module_Destroy">Module.Destroy()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as a hash function for a particular type.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_WindowManager_OnTick">OnTick</a></td><td>
Called when the simulation is ticked by underlying operating system, game engine, or potato. Each of these system ticks is called at unpredictable rates, however if not a system tick that means the simulation has processed enough of them to fire off event for fixed interval that is set in the core simulation by constant in milliseconds.
 (Overrides <a href="M_WolfCurses_Module_OnTick">Module.OnTick(Boolean, Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#windowmanager-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_WolfCurses_AttributeExtensions_ToDescriptionAttribute">ToDescriptionAttribute</a></td><td>
Attempts to grab description attribute from any object.
 (Defined by <a href="T_WolfCurses_AttributeExtensions">AttributeExtensions</a>.)</td></tr></table>&nbsp;
<a href="#windowmanager-class">Back to Top</a>

## Version Information


#### Wolf Curses
Supported in: 0.1<br />

## See Also


#### Reference
<a href="N_WolfCurses">WolfCurses Namespace</a><br />