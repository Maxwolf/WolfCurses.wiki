# Window(*TCommands*, *TData*) Class
 

Facilitates the ability to control the entire simulation with the passes interface reference. Server simulation keeps track of all currently loaded game modes and will only tick the top-most one so they can be stacked and clear out until there are none.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/cfttsh47" target="_blank">System.Collections.Generic.Comparer</a>(<a href="T_WolfCurses_IWindow">IWindow</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;WolfCurses.Window(TCommands, TData)<br />
**Namespace:**&nbsp;<a href="N_WolfCurses">WolfCurses</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public abstract class Window<TCommands, TData> : Comparer<IWindow>, 
	IComparable<Window<TCommands, TData>>, IEquatable<Window<TCommands, TData>>, 
	IEqualityComparer<Window<TCommands, TData>>, IWindow, IComparer<IWindow>, 
	IComparable<IWindow>, ITick
where TCommands : struct, new(), IComparable, IFormattable, IConvertible
where TData : new(), WindowData

```


#### Type Parameters
&nbsp;<dl><dt>TCommands</dt><dd>Enumeration of all the available commands this window supports.</dd><dt>TData</dt><dd>Window data class that will be used for this window.</dd></dl>&nbsp;
The Window(TCommands, TData) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_WolfCurses_Window_2__ctor">Window(TCommands, TData)</a></td><td>
Initializes a new instance of the Window(TCommands, TData) class.</td></tr></table>&nbsp;
<a href="#window(*tcommands*,-*tdata*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_Window_2_AcceptsInput">AcceptsInput</a></td><td>
Determines if user input is currently allowed to be typed and filled into the input buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_Window_2_CurrentForm">CurrentForm</a></td><td>
Holds the current state which this Windows is in, a Windows will cycle through available states until it is finished and then detach.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_WolfCurses_Window_2_MenuFooter">MenuFooter</a></td><td>
Similar to the header this will define some text that should go below the menu selection but before the user input field.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_WolfCurses_Window_2_MenuHeader">MenuHeader</a></td><td>
Defines the text prefix which will go above the menu, used to show any useful information the game Windows might need to at the top of menu selections.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_Window_2_ShouldRemoveMode">ShouldRemoveMode</a></td><td>
Determines if the game Windows should not be ticked if it is active but instead removed. The Windows when set to being removed will not actually be removed until the simulation attempts to tick it and realizes that this is set to true and then it will be removed.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_WolfCurses_Window_2_UserData">UserData</a></td><td>
Intended to be overridden in abstract class by generics to provide method to return object that contains all the data for parent game Windows.</td></tr></table>&nbsp;
<a href="#window(*tcommands*,-*tdata*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_WolfCurses_Window_2_AddCommand">AddCommand</a></td><td>
Adds a new game menu selection with description pulled from attribute on input enumeration. This override is not meant for menu selections where you want to manually specify the description of the menu item, this way it will be pulled from enum description attribute.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_WolfCurses_Window_2_ClearCommands">ClearCommands</a></td><td>
Forces the menu choices to be cleared out, this is used by modes like the store to refresh the data shown in the menu to match purchasing decisions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Window_2_ClearForm">ClearForm</a></td><td>
Removes the current state from the active game Windows.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Window_2_Compare">Compare</a></td><td>
The compare.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2y07t0wt" target="_blank">Comparer(T).Compare(T, T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Window_2_CompareTo">CompareTo(IWindow)</a></td><td>
The compare to.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Window_2_CompareTo_1">CompareTo(Window(TCommands, TData))</a></td><td>
The compare to.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Window_2_Equals">Equals(Window(TCommands, TData))</a></td><td>
The equals.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Window_2_Equals_1">Equals(Window(TCommands, TData), Window(TCommands, TData))</a></td><td>
The equals.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Window_2_GetHashCode">GetHashCode()</a></td><td>
The get hash code.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Window_2_GetHashCode_1">GetHashCode(Window(TCommands, TData))</a></td><td>
The get hash code.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_WolfCurses_Window_2_OnFormChange">OnFormChange</a></td><td>
Allows underlying parent game Windows to the state understand it changed.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_WolfCurses_Window_2_OnModeRemoved">OnModeRemoved</a></td><td>
Fired when this game Windows is removed from the list of available and ticked modes in the simulation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Window_2_OnRenderWindow">OnRenderWindow</a></td><td>
Fired by simulation when it wants to request latest text user interface data for the game Windows, this is used to display to user console specific information about what the simulation wants.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Window_2_OnTick">OnTick</a></td><td>
Called when the simulation is ticked by underlying operating system, game engine, or potato. Each of these system ticks is called at unpredictable rates, however if not a system tick that means the simulation has processed enough of them to fire off event for fixed interval that is set in the core simulation by constant in milliseconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Window_2_OnWindowActivate">OnWindowActivate</a></td><td>
Called when the Windows manager in simulation makes this Windows the currently active game Windows. Depending on order of modes this might not get called until the Windows is actually ticked by the simulation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Window_2_OnWindowAdded">OnWindowAdded</a></td><td>
Fired when the simulation adds a game Windows that is not this Windows. Used to execute code in other modes that are not the active Windows anymore one last time.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Window_2_OnWindowPostCreate">OnWindowPostCreate</a></td><td>
Called after the Windows has been added to list of modes and made active.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Window_2_RemoveWindowNextTick">RemoveWindowNextTick</a></td><td>
Sets the flag for this game Windows to be removed the next time it is ticked by the simulation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Window_2_SendCommand">SendCommand</a></td><td>
Fired by messaging system or user interface that wants to interact with the simulation by sending string input that should be able to be parsed into a valid input that can be run on the current game Windows.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Window_2_SetForm">SetForm</a></td><td>
Creates and adds the specified type of state to currently active game Windows.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Window_2_ToString">ToString</a></td><td>
The to string.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#window(*tcommands*,-*tdata*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_WolfCurses_AttributeExtensions_ToDescriptionAttribute">ToDescriptionAttribute</a></td><td>
Attempts to grab description attribute from any object.
 (Defined by <a href="T_WolfCurses_AttributeExtensions">AttributeExtensions</a>.)</td></tr></table>&nbsp;
<a href="#window(*tcommands*,-*tdata*)-class">Back to Top</a>

## Version Information


#### Wolf Curses
Supported in: 0.1<br />

## See Also


#### Reference
<a href="N_WolfCurses">WolfCurses Namespace</a><br />