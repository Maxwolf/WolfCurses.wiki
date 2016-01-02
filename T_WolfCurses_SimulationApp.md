# SimulationApp Class
 

Base simulation application class object. This class should not be declared directly but inherited by actual instance of game controller.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;WolfCurses.SimulationApp<br />
**Namespace:**&nbsp;<a href="N_WolfCurses">WolfCurses</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public abstract class SimulationApp : ITick
```

The SimulationApp type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_WolfCurses_SimulationApp__ctor">SimulationApp</a></td><td>
Initializes a new instance of the SimulationApp class.</td></tr></table>&nbsp;
<a href="#simulationapp-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_SimulationApp_AllowedWindows">AllowedWindows</a></td><td>
Determines what windows the simulation will be capable of using and creating using the window managers factory.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_SimulationApp_InputManager">InputManager</a></td><td>
Handles input from the users keyboard, holds an input buffer and will push it to the simulation when return key is pressed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_SimulationApp_IsClosing">IsClosing</a></td><td>
Determines if the simulation is currently closing down.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_SimulationApp_Random">Random</a></td><td>
Used for rolling the virtual dice in the simulation to determine the outcome of various events.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_SimulationApp_SceneGraph">SceneGraph</a></td><td>
Shows the current state of the simulation as text only interface (TUI). Uses default constants if the attached Windows or state does not override this functionality and it is ticked.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_SimulationApp_WindowManager">WindowManager</a></td><td>
Keeps track of the currently attached game Windows, which one is active, and getting text user interface data.</td></tr></table>&nbsp;
<a href="#simulationapp-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_SimulationApp_Destroy">Destroy</a></td><td>
Fired when the simulation is closing and needs to clear out any data structures that it created so the program can exit cleanly.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as a hash function for a particular type.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_WolfCurses_SimulationApp_OnFirstTick">OnFirstTick</a></td><td>
Fired when the ticker receives the first system tick event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_WolfCurses_SimulationApp_OnPreDestroy">OnPreDestroy</a></td><td>
Called when simulation is about to destroy itself, but right before it actually does it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_SimulationApp_OnPreRender">OnPreRender</a></td><td>
Called by the text user interface scene graph renderer before it asks the active window to render itself out for display.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_SimulationApp_OnTick">OnTick</a></td><td>
Called when the simulation is ticked by underlying operating system, game engine, or potato. Each of these system ticks is called at unpredictable rates, however if not a system tick that means the simulation has processed enough of them to fire off event for fixed interval that is set in the core simulation by constant in milliseconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_SimulationApp_Restart">Restart</a></td><td>
Creates and or clears data sets required for game simulation and attaches the travel menu and the main menu to make the program completely restarted as if fresh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#simulationapp-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_WolfCurses_SimulationApp_SHOW_COMMANDS">SHOW_COMMANDS</a></td><td>
Determines if the dynamic menu system should show the command names or only numbers. If false then only numbers will be shown.</td></tr></table>&nbsp;
<a href="#simulationapp-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_WolfCurses_AttributeExtensions_ToDescriptionAttribute">ToDescriptionAttribute</a></td><td>
Attempts to grab description attribute from any object.
 (Defined by <a href="T_WolfCurses_AttributeExtensions">AttributeExtensions</a>.)</td></tr></table>&nbsp;
<a href="#simulationapp-class">Back to Top</a>

## Version Information


#### Wolf Curses
Supported in: 0.1<br />

## See Also


#### Reference
<a href="N_WolfCurses">WolfCurses Namespace</a><br />